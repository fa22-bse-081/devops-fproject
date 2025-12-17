-- ============================================
-- CLEAN SETUP (drops old tables / constraints)
-- ============================================
DROP TABLE IF EXISTS public.assets CASCADE;
DROP TABLE IF EXISTS public.categories CASCADE;
DROP TABLE IF EXISTS public.pumps CASCADE;
DROP TABLE IF EXISTS public.users CASCADE;

-- =========================
-- USERS
-- =========================
CREATE TABLE public.users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(10) DEFAULT 'admin' CHECK (role IN ('admin', 'user')),
  created_at TIMESTAMP DEFAULT now()
);

INSERT INTO public.users (username, password_hash, role)
VALUES ('admin', '12345678', 'admin');

-- =========================
-- PUMPS
-- =========================
CREATE TABLE public.pumps (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  location VARCHAR(255) NOT NULL,
  manager VARCHAR(120) NOT NULL,
  asset_count INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT now()
);

-- =========================
-- CATEGORIES
-- =========================
CREATE TABLE public.categories (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  created_at timestamptz default now()
);

-- =========================
-- ASSETS
-- =========================
-- pump_id is OPTIONAL (assets can exist independently)
CREATE TABLE public.assets (
  id SERIAL PRIMARY KEY,
  pump_id INTEGER NULL,
  serial_number VARCHAR(50) NOT NULL,
  asset_name VARCHAR(200) NOT NULL,
  assetNumber VARCHAR(50) NOT NULL,
  barcode VARCHAR(64),
  quantity INTEGER DEFAULT 1,
  units VARCHAR(32) NOT NULL,
  remarks VARCHAR(255),
  category_id uuid NULL,
  created_at TIMESTAMP DEFAULT now()
);

-- Correct FK + helpful indexes
ALTER TABLE public.assets
  ADD CONSTRAINT assets_pump_id_fkey
  FOREIGN KEY (pump_id) REFERENCES public.pumps(id)
  ON DELETE SET NULL;

ALTER TABLE public.assets
  ADD CONSTRAINT assets_category_id_fkey
  FOREIGN KEY (category_id) REFERENCES public.categories(id)
  ON DELETE SET NULL;

CREATE INDEX idx_assets_pump_id ON public.assets (pump_id);
CREATE INDEX idx_assets_category_id ON public.assets (category_id);

ALTER TABLE public.assets RENAME COLUMN "assetnumber" TO asset_number;

ALTER TABLE public.assets
ADD COLUMN asset_value NUMERIC(12, 2) DEFAULT 0;

ALTER TABLE public.assets
  ADD CONSTRAINT asset_value_nonnegative CHECK (asset_value >= 0);

-- ============================================
-- PATCH 2025-11-17: Asset allocations support
-- (Run this block on Supabase to enable multi-station assignments)
-- ============================================

CREATE TABLE IF NOT EXISTS public.asset_assignments (
  id SERIAL PRIMARY KEY,
  asset_id INTEGER NOT NULL REFERENCES public.assets(id) ON DELETE CASCADE,
  pump_id INTEGER NOT NULL REFERENCES public.pumps(id) ON DELETE CASCADE,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE UNIQUE INDEX IF NOT EXISTS asset_assignments_asset_id_pump_id_idx
  ON public.asset_assignments(asset_id, pump_id);

CREATE OR REPLACE FUNCTION public.set_asset_assignments_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS set_asset_assignments_updated_at
ON public.asset_assignments;

CREATE TRIGGER set_asset_assignments_updated_at
BEFORE UPDATE ON public.asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.set_asset_assignments_updated_at();

CREATE OR REPLACE FUNCTION public.check_asset_assignment_capacity()
RETURNS TRIGGER AS $$
DECLARE
  target_asset_id INTEGER := COALESCE(NEW.asset_id, OLD.asset_id);
  asset_qty INTEGER;
  assigned_total INTEGER;
BEGIN
  IF target_asset_id IS NULL THEN
    RETURN NEW;
  END IF;

  SELECT quantity INTO asset_qty
  FROM public.assets
  WHERE id = target_asset_id;

  IF asset_qty IS NULL THEN
    RETURN NEW;
  END IF;

  IF TG_OP = 'UPDATE' THEN
    SELECT COALESCE(SUM(quantity), 0)
      INTO assigned_total
    FROM public.asset_assignments
    WHERE asset_id = target_asset_id
      AND id <> OLD.id;
  ELSE
    SELECT COALESCE(SUM(quantity), 0)
      INTO assigned_total
    FROM public.asset_assignments
    WHERE asset_id = target_asset_id;
  END IF;

  IF TG_OP IN ('INSERT', 'UPDATE') THEN
    assigned_total := assigned_total + COALESCE(NEW.quantity, 0);
  END IF;

  IF assigned_total > asset_qty THEN
    RAISE EXCEPTION
      'Assigned quantity % exceeds available quantity % for asset %',
      assigned_total,
      asset_qty,
      target_asset_id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS check_asset_assignment_capacity
ON public.asset_assignments;

CREATE TRIGGER check_asset_assignment_capacity
BEFORE INSERT OR UPDATE ON public.asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.check_asset_assignment_capacity();

-- ============================================
-- PATCH: Purchase Batches System
-- (Run this block on Supabase to enable purchase batch tracking)
-- This allows tracking different purchase prices for the same asset
-- ============================================

-- Create asset_purchase_batches table
CREATE TABLE IF NOT EXISTS public.asset_purchase_batches (
  id SERIAL PRIMARY KEY,
  asset_id INTEGER NOT NULL REFERENCES public.assets(id) ON DELETE CASCADE,
  purchase_date TIMESTAMP NOT NULL DEFAULT now(),
  purchase_price NUMERIC(12, 2) NOT NULL CHECK (purchase_price >= 0),
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  remaining_quantity INTEGER NOT NULL CHECK (remaining_quantity >= 0),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_asset_purchase_batches_asset_id ON public.asset_purchase_batches(asset_id);
CREATE INDEX IF NOT EXISTS idx_asset_purchase_batches_purchase_date ON public.asset_purchase_batches(purchase_date);

-- Create assignment_batch_allocations table (junction table)
-- This links assignments to specific batches for exact cost tracking
CREATE TABLE IF NOT EXISTS public.assignment_batch_allocations (
  id SERIAL PRIMARY KEY,
  assignment_id INTEGER NOT NULL REFERENCES public.asset_assignments(id) ON DELETE CASCADE,
  batch_id INTEGER NOT NULL REFERENCES public.asset_purchase_batches(id) ON DELETE CASCADE,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_assignment_batch_allocations_assignment_id ON public.assignment_batch_allocations(assignment_id);
CREATE INDEX IF NOT EXISTS idx_assignment_batch_allocations_batch_id ON public.assignment_batch_allocations(batch_id);

-- Function to update batch remaining_quantity when allocations change
CREATE OR REPLACE FUNCTION public.update_batch_remaining_quantity()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity - NEW.quantity,
        updated_at = now()
    WHERE id = NEW.batch_id;
  ELSIF TG_OP = 'DELETE' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity + OLD.quantity,
        updated_at = now()
    WHERE id = OLD.batch_id;
  ELSIF TG_OP = 'UPDATE' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity + OLD.quantity - NEW.quantity,
        updated_at = now()
    WHERE id = NEW.batch_id;
  END IF;
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- Trigger to update batch quantities automatically
DROP TRIGGER IF EXISTS trigger_update_batch_remaining_quantity ON public.assignment_batch_allocations;
CREATE TRIGGER trigger_update_batch_remaining_quantity
AFTER INSERT OR UPDATE OR DELETE ON public.assignment_batch_allocations
FOR EACH ROW
EXECUTE FUNCTION public.update_batch_remaining_quantity();

-- Function to update batch updated_at timestamp
CREATE OR REPLACE FUNCTION public.set_batch_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS set_batch_updated_at ON public.asset_purchase_batches;
CREATE TRIGGER set_batch_updated_at
BEFORE UPDATE ON public.asset_purchase_batches
FOR EACH ROW
EXECUTE FUNCTION public.set_batch_updated_at();

-- ============================================
-- MIGRATION: Create batches for existing assets
-- Run this AFTER the batch tables are created
-- This creates batches for assets that don't have any batches yet
-- ============================================

-- Create batches for existing assets that have asset_value and quantity
-- but no batches yet
INSERT INTO public.asset_purchase_batches (
  asset_id,
  purchase_date,
  purchase_price,
  quantity,
  remaining_quantity,
  created_at
)
SELECT 
  a.id as asset_id,
  a.created_at as purchase_date,
  COALESCE(a.asset_value, 0) as purchase_price,
  COALESCE(a.quantity, 0) as quantity,
  -- Calculate remaining quantity: total quantity minus assigned quantity
  COALESCE(a.quantity, 0) - COALESCE(
    (SELECT SUM(aa.quantity) 
     FROM public.asset_assignments aa 
     WHERE aa.asset_id = a.id), 
    0
  ) as remaining_quantity,
  a.created_at
FROM public.assets a
WHERE 
  -- Only for assets that don't have any batches yet
  NOT EXISTS (
    SELECT 1 
    FROM public.asset_purchase_batches apb 
    WHERE apb.asset_id = a.id
  )
  -- Only for assets with valid quantity and price
  AND a.quantity > 0
  AND a.asset_value > 0;

-- After creating batches, we need to create batch allocations for existing assignments
-- This links existing assignments to the newly created batches using FIFO
DO $$
DECLARE
  assignment_rec RECORD;
  batch_rec RECORD;
  remaining_to_allocate INTEGER;
  to_allocate INTEGER;
BEGIN
  -- Loop through all assignments
  FOR assignment_rec IN 
    SELECT aa.id as assignment_id, aa.asset_id, aa.quantity
    FROM public.asset_assignments aa
    WHERE NOT EXISTS (
      SELECT 1 
      FROM public.assignment_batch_allocations aba 
      WHERE aba.assignment_id = aa.id
    )
  LOOP
    remaining_to_allocate := assignment_rec.quantity;
    
    -- Get batches for this asset in FIFO order (oldest first)
    FOR batch_rec IN
      SELECT id, remaining_quantity, purchase_price
      FROM public.asset_purchase_batches
      WHERE asset_id = assignment_rec.asset_id
        AND remaining_quantity > 0
      ORDER BY purchase_date ASC, id ASC
    LOOP
      EXIT WHEN remaining_to_allocate <= 0;
      
      -- Allocate from this batch (up to what's available)
      to_allocate := LEAST(remaining_to_allocate, batch_rec.remaining_quantity);
      
      -- Create allocation record
      INSERT INTO public.assignment_batch_allocations (
        assignment_id,
        batch_id,
        quantity
      ) VALUES (
        assignment_rec.assignment_id,
        batch_rec.id,
        to_allocate
      );
      
      -- Update remaining to allocate
      remaining_to_allocate := remaining_to_allocate - to_allocate;
    END LOOP;
  END LOOP;
END $$;

-- Verify the migration
SELECT 
  'Total assets' as metric,
  COUNT(*) as count
FROM public.assets
UNION ALL
SELECT 
  'Assets with batches' as metric,
  COUNT(DISTINCT asset_id) as count
FROM public.asset_purchase_batches
UNION ALL
SELECT 
  'Total batches created' as metric,
  COUNT(*) as count
FROM public.asset_purchase_batches
UNION ALL
SELECT 
  'Assignments with batch allocations' as metric,
  COUNT(DISTINCT assignment_id) as count
FROM public.assignment_batch_allocations;


-- ============================================
-- PATCH: Add remarks column to asset_purchase_batches
-- (Run this to add remarks support to batches)
-- ============================================

-- Add remarks column to asset_purchase_batches table if it doesn't exist
DO $$ 
BEGIN
  IF NOT EXISTS (
    SELECT 1 
    FROM information_schema.columns 
    WHERE table_schema = 'public' 
    AND table_name = 'asset_purchase_batches' 
    AND column_name = 'remarks'
  ) THEN
    ALTER TABLE public.asset_purchase_batches 
    ADD COLUMN remarks VARCHAR(255);
  END IF;
END $$;

-- ============================================
-- PATCH: Move serial numbers to batches
-- ============================================

-- Allow assets to be created without a serial number
ALTER TABLE public.assets
  ALTER COLUMN serial_number DROP NOT NULL;

-- Ensure batches store the serial number provided during inventory intake
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1
    FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'asset_purchase_batches'
      AND column_name = 'serial_number'
  ) THEN
    ALTER TABLE public.asset_purchase_batches
      ADD COLUMN serial_number VARCHAR(50);
  END IF;
END $$;

-- Ensure batches also store barcode data captured during inventory intake
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1
    FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'asset_purchase_batches'
      AND column_name = 'barcode'
  ) THEN
    ALTER TABLE public.asset_purchase_batches
      ADD COLUMN barcode VARCHAR(64);
  END IF;
END $$;


-- ============================================
-- PATCH: Extend pumps with contact and remarks
-- ============================================
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1
    FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'pumps'
      AND column_name = 'contact_number'
  ) THEN
    ALTER TABLE public.pumps ADD COLUMN contact_number VARCHAR(50);
  END IF;

  IF NOT EXISTS (
    SELECT 1
    FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'pumps'
      AND column_name = 'remarks'
  ) THEN
    ALTER TABLE public.pumps ADD COLUMN remarks TEXT;
  END IF;
END $$;


-- ============================================
-- PATCH: Batch Name Field
-- ============================================
-- Add batch_name column to asset_purchase_batches table
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1
    FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'asset_purchase_batches'
      AND column_name = 'batch_name'
  ) THEN
    ALTER TABLE public.asset_purchase_batches
      ADD COLUMN batch_name VARCHAR(255);
  END IF;
END $$;

-- ============================================
-- PATCH: Employee Assignment Feature
-- ============================================

-- Create employees table
CREATE TABLE IF NOT EXISTS public.employees (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  employee_id VARCHAR(100) UNIQUE,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_employees_employee_id ON public.employees(employee_id);

-- Create employee_asset_assignments table
-- This tracks which employee has which assets from which batch
CREATE TABLE IF NOT EXISTS public.employee_asset_assignments (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER NOT NULL REFERENCES public.employees(id) ON DELETE CASCADE,
  batch_id INTEGER NOT NULL REFERENCES public.asset_purchase_batches(id) ON DELETE CASCADE,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  assignment_date TIMESTAMP NOT NULL DEFAULT now(),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_employee_asset_assignments_employee_id ON public.employee_asset_assignments(employee_id);
CREATE INDEX IF NOT EXISTS idx_employee_asset_assignments_batch_id ON public.employee_asset_assignments(batch_id);
CREATE INDEX IF NOT EXISTS idx_employee_asset_assignments_assignment_date ON public.employee_asset_assignments(assignment_date);

-- Function to update batch remaining_quantity when employee assignments change
CREATE OR REPLACE FUNCTION public.update_batch_remaining_quantity_from_employee()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity - NEW.quantity,
        updated_at = now()
    WHERE id = NEW.batch_id;
  ELSIF TG_OP = 'DELETE' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity + OLD.quantity,
        updated_at = now()
    WHERE id = OLD.batch_id;
  ELSIF TG_OP = 'UPDATE' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity + OLD.quantity - NEW.quantity,
        updated_at = now()
    WHERE id = NEW.batch_id;
  END IF;
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- Trigger to update batch quantities automatically when employee assignments change
DROP TRIGGER IF EXISTS trigger_update_batch_remaining_quantity_from_employee ON public.employee_asset_assignments;
CREATE TRIGGER trigger_update_batch_remaining_quantity_from_employee
AFTER INSERT OR UPDATE OR DELETE ON public.employee_asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.update_batch_remaining_quantity_from_employee();

-- Function to check that employee assignment quantity doesn't exceed batch remaining quantity
CREATE OR REPLACE FUNCTION public.check_employee_assignment_capacity()
RETURNS TRIGGER AS $$
DECLARE
  batch_remaining INTEGER;
BEGIN
  SELECT remaining_quantity INTO batch_remaining
  FROM public.asset_purchase_batches
  WHERE id = NEW.batch_id;

  IF batch_remaining IS NULL THEN
    RAISE EXCEPTION 'Batch % does not exist', NEW.batch_id;
  END IF;

  IF TG_OP = 'UPDATE' THEN
    -- For updates, we need to account for the old quantity being returned
    batch_remaining := batch_remaining + OLD.quantity;
  END IF;

  IF NEW.quantity > batch_remaining THEN
    RAISE EXCEPTION 
      'Cannot assign quantity % from batch %. Only % remaining.',
      NEW.quantity,
      NEW.batch_id,
      batch_remaining;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger to enforce capacity constraints
DROP TRIGGER IF EXISTS check_employee_assignment_capacity ON public.employee_asset_assignments;
CREATE TRIGGER check_employee_assignment_capacity
BEFORE INSERT OR UPDATE ON public.employee_asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.check_employee_assignment_capacity();

-- Function to update employee assignment updated_at timestamp
CREATE OR REPLACE FUNCTION public.set_employee_assignment_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS set_employee_assignment_updated_at ON public.employee_asset_assignments;
CREATE TRIGGER set_employee_assignment_updated_at
BEFORE UPDATE ON public.employee_asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.set_employee_assignment_updated_at();


-- ============================================
-- PATCH: Departments Feature
-- ============================================

-- Create departments table
CREATE TABLE IF NOT EXISTS public.departments (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  manager VARCHAR(120) NOT NULL,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_departments_name ON public.departments(name);

-- Create employee_department_assignments table
-- This tracks which employees are assigned to which departments
CREATE TABLE IF NOT EXISTS public.employee_department_assignments (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER NOT NULL REFERENCES public.employees(id) ON DELETE CASCADE,
  department_id INTEGER NOT NULL REFERENCES public.departments(id) ON DELETE CASCADE,
  assigned_at TIMESTAMP NOT NULL DEFAULT now(),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  UNIQUE(employee_id, department_id)
);

CREATE INDEX IF NOT EXISTS idx_employee_department_assignments_employee_id ON public.employee_department_assignments(employee_id);
CREATE INDEX IF NOT EXISTS idx_employee_department_assignments_department_id ON public.employee_department_assignments(department_id);

-- Function to update department updated_at timestamp
CREATE OR REPLACE FUNCTION public.set_department_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS set_department_updated_at ON public.departments;
CREATE TRIGGER set_department_updated_at
BEFORE UPDATE ON public.departments
FOR EACH ROW
EXECUTE FUNCTION public.set_department_updated_at();

-- Function to update employee_department_assignment updated_at timestamp
CREATE OR REPLACE FUNCTION public.set_employee_department_assignment_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS set_employee_department_assignment_updated_at ON public.employee_department_assignments;
CREATE TRIGGER set_employee_department_assignment_updated_at
BEFORE UPDATE ON public.employee_department_assignments
FOR EACH ROW
EXECUTE FUNCTION public.set_employee_department_assignment_updated_at();  


-- ============================================
-- MIGRATION: Move serial_number/barcode from batches to assignments
-- Run this migration to refactor serialized inventory tracking
-- ============================================

-- Step 1: Add serial_number and barcode to assignment_batch_allocations
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'serial_number'
  ) THEN
    ALTER TABLE public.assignment_batch_allocations
      ADD COLUMN serial_number VARCHAR(50);
  END IF;

  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'barcode'
  ) THEN
    ALTER TABLE public.assignment_batch_allocations
      ADD COLUMN barcode VARCHAR(64);
  END IF;
END $$;

-- Step 2: Add unique constraints for serial_number and barcode
DO $$
BEGIN
  -- Add unique constraint on serial_number if it doesn't exist
  IF NOT EXISTS (
    SELECT 1 FROM pg_constraint
    WHERE conname = 'assignment_batch_allocations_serial_number_key'
  ) THEN
    ALTER TABLE public.assignment_batch_allocations
      ADD CONSTRAINT assignment_batch_allocations_serial_number_key UNIQUE (serial_number);
  END IF;

  -- Add unique constraint on barcode if it doesn't exist
  IF NOT EXISTS (
    SELECT 1 FROM pg_constraint
    WHERE conname = 'assignment_batch_allocations_barcode_key'
  ) THEN
    ALTER TABLE public.assignment_batch_allocations
      ADD CONSTRAINT assignment_batch_allocations_barcode_key UNIQUE (barcode);
  END IF;
END $$;

-- Step 3: Remove quantity column from assignment_batch_allocations
-- NOTE: This will fail if there are existing records with quantity > 1
-- You may need to manually split those records first
DO $$
BEGIN
  IF EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'quantity'
  ) THEN
    -- Check if any records have quantity > 1
    IF EXISTS (SELECT 1 FROM public.assignment_batch_allocations WHERE quantity > 1) THEN
      RAISE EXCEPTION 'Cannot remove quantity column: Some allocations have quantity > 1. Please split these records manually first.';
    END IF;
    ALTER TABLE public.assignment_batch_allocations DROP COLUMN quantity;
  END IF;
END $$;

-- Step 4: Add serial_number and barcode to employee_asset_assignments
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'serial_number'
  ) THEN
    ALTER TABLE public.employee_asset_assignments
      ADD COLUMN serial_number VARCHAR(50);
  END IF;

  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'barcode'
  ) THEN
    ALTER TABLE public.employee_asset_assignments
      ADD COLUMN barcode VARCHAR(64);
  END IF;
END $$;

-- Step 5: Add unique constraints for employee assignments
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM pg_constraint
    WHERE conname = 'employee_asset_assignments_serial_number_key'
  ) THEN
    ALTER TABLE public.employee_asset_assignments
      ADD CONSTRAINT employee_asset_assignments_serial_number_key UNIQUE (serial_number);
  END IF;

  IF NOT EXISTS (
    SELECT 1 FROM pg_constraint
    WHERE conname = 'employee_asset_assignments_barcode_key'
  ) THEN
    ALTER TABLE public.employee_asset_assignments
      ADD CONSTRAINT employee_asset_assignments_barcode_key UNIQUE (barcode);
  END IF;
END $$;

-- Step 6: Remove quantity column from employee_asset_assignments
DO $$
BEGIN
  IF EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'quantity'
  ) THEN
    -- Check if any records have quantity > 1
    IF EXISTS (SELECT 1 FROM public.employee_asset_assignments WHERE quantity > 1) THEN
      RAISE EXCEPTION 'Cannot remove quantity column: Some employee assignments have quantity > 1. Please split these records manually first.';
    END IF;
    ALTER TABLE public.employee_asset_assignments DROP COLUMN quantity;
  END IF;
END $$;

-- Step 7: Remove serial_number and barcode from asset_purchase_batches
DO $$
BEGIN
  IF EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'asset_purchase_batches'
      AND column_name = 'serial_number'
  ) THEN
    ALTER TABLE public.asset_purchase_batches DROP COLUMN serial_number;
  END IF;

  IF EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'asset_purchase_batches'
      AND column_name = 'barcode'
  ) THEN
    ALTER TABLE public.asset_purchase_batches DROP COLUMN barcode;
  END IF;
END $$;

-- ============================================
-- MIGRATION: Move from quantity-based to item-based tracking
-- Run this entire section to migrate from quantity fields to serial_number/barcode
-- Date: 2025-12-04
-- ============================================

-- STEP 1: Split existing assignment_batch_allocations records with quantity > 1
-- This creates individual records for each item
-- Skip this step if quantity column doesn't exist (already migrated)
DO $$
DECLARE
  rec RECORD;
  i INTEGER;
  quantity_exists BOOLEAN;
BEGIN
  -- Check if quantity column exists
  SELECT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'quantity'
  ) INTO quantity_exists;

  -- Only process if quantity column exists
  IF quantity_exists THEN
    -- Process each allocation with quantity > 1
    FOR rec IN 
      SELECT id, assignment_id, batch_id, quantity 
      FROM public.assignment_batch_allocations 
      WHERE quantity > 1
      ORDER BY id
    LOOP
      -- Create (quantity - 1) additional records
      FOR i IN 2..rec.quantity LOOP
        INSERT INTO public.assignment_batch_allocations (assignment_id, batch_id, quantity, created_at)
        VALUES (rec.assignment_id, rec.batch_id, 1, (SELECT created_at FROM public.assignment_batch_allocations WHERE id = rec.id));
      END LOOP;
      
      -- Update the original record to quantity = 1
      UPDATE public.assignment_batch_allocations 
      SET quantity = 1 
      WHERE id = rec.id;
    END LOOP;
  END IF;
END $$;

-- STEP 2: Split existing employee_asset_assignments records with quantity > 1
-- Skip this step if quantity column doesn't exist (already migrated)
DO $$
DECLARE
  rec RECORD;
  i INTEGER;
  quantity_exists BOOLEAN;
BEGIN
  -- Check if quantity column exists
  SELECT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'quantity'
  ) INTO quantity_exists;

  -- Only process if quantity column exists
  IF quantity_exists THEN
    FOR rec IN 
      SELECT id, employee_id, batch_id, quantity, assignment_date, created_at
      FROM public.employee_asset_assignments 
      WHERE quantity > 1
      ORDER BY id
    LOOP
      -- Create (quantity - 1) additional records
      FOR i IN 2..rec.quantity LOOP
        INSERT INTO public.employee_asset_assignments (employee_id, batch_id, quantity, assignment_date, created_at)
        VALUES (rec.employee_id, rec.batch_id, 1, rec.assignment_date, rec.created_at);
      END LOOP;
      
      -- Update the original record to quantity = 1
      UPDATE public.employee_asset_assignments 
      SET quantity = 1 
      WHERE id = rec.id;
    END LOOP;
  END IF;
END $$;

-- STEP 3: Add serial_number and barcode columns to assignment_batch_allocations
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'serial_number'
  ) THEN
    ALTER TABLE public.assignment_batch_allocations
      ADD COLUMN serial_number VARCHAR(50);
  END IF;

  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'barcode'
  ) THEN
    ALTER TABLE public.assignment_batch_allocations
      ADD COLUMN barcode VARCHAR(64);
  END IF;
END $$;

-- STEP 4: Add serial_number and barcode columns to employee_asset_assignments
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'serial_number'
  ) THEN
    ALTER TABLE public.employee_asset_assignments
      ADD COLUMN serial_number VARCHAR(50);
  END IF;

  IF NOT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'barcode'
  ) THEN
    ALTER TABLE public.employee_asset_assignments
      ADD COLUMN barcode VARCHAR(64);
  END IF;
END $$;

-- STEP 5: Update trigger function for assignment_batch_allocations
-- Each record now represents 1 item, so we subtract/add 1
CREATE OR REPLACE FUNCTION public.update_batch_remaining_quantity()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity - 1,
        updated_at = now()
    WHERE id = NEW.batch_id;
  ELSIF TG_OP = 'DELETE' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity + 1,
        updated_at = now()
    WHERE id = OLD.batch_id;
  ELSIF TG_OP = 'UPDATE' THEN
    -- If batch_id changes, adjust both batches
    IF OLD.batch_id != NEW.batch_id THEN
      UPDATE public.asset_purchase_batches
      SET remaining_quantity = remaining_quantity + 1,
          updated_at = now()
      WHERE id = OLD.batch_id;
      UPDATE public.asset_purchase_batches
      SET remaining_quantity = remaining_quantity - 1,
          updated_at = now()
      WHERE id = NEW.batch_id;
    END IF;
  END IF;
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- STEP 6: Update trigger function for employee_asset_assignments
-- Each record now represents 1 item, so we subtract/add 1
CREATE OR REPLACE FUNCTION public.update_batch_remaining_quantity_from_employee()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity - 1,
        updated_at = now()
    WHERE id = NEW.batch_id;
  ELSIF TG_OP = 'DELETE' THEN
    UPDATE public.asset_purchase_batches
    SET remaining_quantity = remaining_quantity + 1,
        updated_at = now()
    WHERE id = OLD.batch_id;
  ELSIF TG_OP = 'UPDATE' THEN
    -- If batch_id changes, adjust both batches
    IF OLD.batch_id != NEW.batch_id THEN
      UPDATE public.asset_purchase_batches
      SET remaining_quantity = remaining_quantity + 1,
          updated_at = now()
      WHERE id = OLD.batch_id;
      UPDATE public.asset_purchase_batches
      SET remaining_quantity = remaining_quantity - 1,
          updated_at = now()
      WHERE id = NEW.batch_id;
    END IF;
  END IF;
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- STEP 7: Update check_employee_assignment_capacity function
-- Each record represents 1 item, so we check if at least 1 is available
CREATE OR REPLACE FUNCTION public.check_employee_assignment_capacity()
RETURNS TRIGGER AS $$
DECLARE
  batch_remaining INTEGER;
BEGIN
  SELECT remaining_quantity INTO batch_remaining
  FROM public.asset_purchase_batches
  WHERE id = NEW.batch_id;

  IF batch_remaining IS NULL THEN
    RAISE EXCEPTION 'Batch % does not exist', NEW.batch_id;
  END IF;

  IF TG_OP = 'UPDATE' AND OLD.batch_id != NEW.batch_id THEN
    -- For batch changes, check the new batch
    SELECT remaining_quantity INTO batch_remaining
    FROM public.asset_purchase_batches
    WHERE id = NEW.batch_id;
  END IF;

  IF batch_remaining < 1 THEN
    RAISE EXCEPTION 
      'Cannot assign item from batch %. No items remaining.',
      NEW.batch_id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- STEP 8: Add unique constraints on serial_number and barcode (allowing NULL)
-- PostgreSQL unique constraints allow multiple NULL values
DO $$
BEGIN
  -- Drop existing constraints if they exist
  ALTER TABLE public.assignment_batch_allocations
    DROP CONSTRAINT IF EXISTS assignment_batch_allocations_serial_number_key;
  ALTER TABLE public.assignment_batch_allocations
    DROP CONSTRAINT IF EXISTS assignment_batch_allocations_barcode_key;

  -- Add unique constraint on serial_number (allows NULL)
  ALTER TABLE public.assignment_batch_allocations
    ADD CONSTRAINT assignment_batch_allocations_serial_number_key 
    UNIQUE (serial_number);

  -- Add unique constraint on barcode (allows NULL)
  ALTER TABLE public.assignment_batch_allocations
    ADD CONSTRAINT assignment_batch_allocations_barcode_key 
    UNIQUE (barcode);
END $$;

DO $$
BEGIN
  -- Drop existing constraints if they exist
  ALTER TABLE public.employee_asset_assignments
    DROP CONSTRAINT IF EXISTS employee_asset_assignments_serial_number_key;
  ALTER TABLE public.employee_asset_assignments
    DROP CONSTRAINT IF EXISTS employee_asset_assignments_barcode_key;

  -- Add unique constraint on serial_number (allows NULL)
  ALTER TABLE public.employee_asset_assignments
    ADD CONSTRAINT employee_asset_assignments_serial_number_key 
    UNIQUE (serial_number);

  -- Add unique constraint on barcode (allows NULL)
  ALTER TABLE public.employee_asset_assignments
    ADD CONSTRAINT employee_asset_assignments_barcode_key 
    UNIQUE (barcode);
END $$;

-- STEP 9: Remove quantity column from assignment_batch_allocations
-- First ensure all quantities are 1 (done in STEP 1)
DO $$
DECLARE
  quantity_exists BOOLEAN;
BEGIN
  -- Check if quantity column exists
  SELECT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'assignment_batch_allocations'
      AND column_name = 'quantity'
  ) INTO quantity_exists;

  IF quantity_exists THEN
    -- Verify all quantities are 1 before removing
    IF EXISTS (SELECT 1 FROM public.assignment_batch_allocations WHERE quantity != 1) THEN
      RAISE EXCEPTION 'Cannot remove quantity column: Some records still have quantity != 1. Please run STEP 1 first.';
    ELSE
      ALTER TABLE public.assignment_batch_allocations DROP COLUMN quantity;
    END IF;
  END IF;
END $$;

-- STEP 10: Remove quantity column from employee_asset_assignments
-- First ensure all quantities are 1 (done in STEP 2)
DO $$
DECLARE
  quantity_exists BOOLEAN;
BEGIN
  -- Check if quantity column exists
  SELECT EXISTS (
    SELECT 1 FROM information_schema.columns
    WHERE table_schema = 'public'
      AND table_name = 'employee_asset_assignments'
      AND column_name = 'quantity'
  ) INTO quantity_exists;

  IF quantity_exists THEN
    -- Verify all quantities are 1 before removing
    IF EXISTS (SELECT 1 FROM public.employee_asset_assignments WHERE quantity != 1) THEN
      RAISE EXCEPTION 'Cannot remove quantity column: Some records still have quantity != 1. Please run STEP 2 first.';
    ELSE
      ALTER TABLE public.employee_asset_assignments DROP COLUMN quantity;
    END IF;
  END IF;
END $$;

-- STEP 11: Recreate triggers to ensure they use updated functions
DROP TRIGGER IF EXISTS trigger_update_batch_remaining_quantity ON public.assignment_batch_allocations;
CREATE TRIGGER trigger_update_batch_remaining_quantity
AFTER INSERT OR UPDATE OR DELETE ON public.assignment_batch_allocations
FOR EACH ROW
EXECUTE FUNCTION public.update_batch_remaining_quantity();

DROP TRIGGER IF EXISTS trigger_update_batch_remaining_quantity_from_employee ON public.employee_asset_assignments;
CREATE TRIGGER trigger_update_batch_remaining_quantity_from_employee
AFTER INSERT OR UPDATE OR DELETE ON public.employee_asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.update_batch_remaining_quantity_from_employee();

DROP TRIGGER IF EXISTS check_employee_assignment_capacity ON public.employee_asset_assignments;
CREATE TRIGGER check_employee_assignment_capacity
BEFORE INSERT OR UPDATE ON public.employee_asset_assignments
FOR EACH ROW
EXECUTE FUNCTION public.check_employee_assignment_capacity();

-- Migration complete!
-- The schema now uses serial_number/barcode per item instead of quantity fields.

-- ============================================
-- PATCH: User Roles and Permissions System
-- (Run this to add role-based access control)
-- Copy and paste this section into Supabase SQL editor
-- ============================================

-- First, increase the VARCHAR length for role column to accommodate longer role names
-- 'viewing_user' is 13 characters and 'assigning_user' is 15 characters
ALTER TABLE public.users 
ALTER COLUMN role TYPE VARCHAR(20);

-- Update users table to support new roles
ALTER TABLE public.users 
DROP CONSTRAINT IF EXISTS users_role_check;

ALTER TABLE public.users
ADD CONSTRAINT users_role_check 
CHECK (role IN ('admin', 'viewing_user', 'assigning_user'));

-- Update existing users to admin role if they were 'user'
UPDATE public.users 
SET role = 'admin' 
WHERE role = 'user' OR role IS NULL;

-- Add default role for new users
ALTER TABLE public.users
ALTER COLUMN role SET DEFAULT 'viewing_user';

-- Ensure admin user exists with admin role
DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM public.users WHERE username = 'admin' AND role = 'admin') THEN
    -- If admin doesn't exist, create it
    IF NOT EXISTS (SELECT 1 FROM public.users WHERE username = 'admin') THEN
      INSERT INTO public.users (username, password_hash, role)
      VALUES ('admin', '12345678', 'admin');
    ELSE
      -- Update existing admin to ensure role is correct
      UPDATE public.users 
      SET role = 'admin' 
      WHERE username = 'admin';
    END IF;
  END IF;
END $$;
