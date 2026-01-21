# 1. Column Name Standardization
Ensures consistent naming across CSV, Pandas, and MySQL
> * Convert all column names to lowercase
> * Replace spaces with underscores
> * Remove duplicate column names (keeps first occurrence)
# 2. Unwanted / Redundant Column Removal
Avoids conflict before re-deriving hub_name correctly
> * Drops hub_name if it already exists in the raw CSV
# 3. Column Renaming (Business Meaning Fix)
Aligns naming with fact table semantics
> * city → hub_name
> * expedited_delivery_ts → expected_delivery_ts
> * order_amount → order_value
# 4. Mandatory Key Validation
Ensures fact table grain integrity
Prevents orphan records in dimensions
> * Removes rows where hub_id or order_id is NULL
# 5. Numeric Data Type Enforcement
Converts numeric columns safely:
> * order_quantity
> * order_value
> * distance_km
# 6. Timestamp Data Type Enforcement
Guarantees MySQL DATETIME compatibility.
Parses datetime fields and coerces errors to NULL:
> * order_placed_ts
> * order_assigned_ts
> * picker_start_ts
> * picker_end_ts
> * expected_delivery_ts
> * rider_pickup_ts
> * rider_drop_ts
# 7. Fact Table Column Selection
Enforces clean fact table schema
Prevents schema drift
> * Keeps only fact-relevant columns
> * Drops extra CSV attributes silently
# 8. Incremental Chunk Loading
Handles very large datasets safely (millions of rows)
> * Reads CSV in 200k chunks
> * Writes to MySQL in 5k insert batches
> * Uses method='multi' for performance
# 9. Dimension De-duplication & Standardization
Ensures complete, clean dimension tables
While creating dimensions:
> * Use SELECT DISTINCT
> * Replace missing names with generated defaults:
> * Hub_(<id>)
> * Picker_(<id>)
> * Rider_(<id>)
