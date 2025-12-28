* All database entities and attributes have singular naming and snake case
  e.g Use 'user' instead of 'users'. 
    Use 'customer_id' in collection 'customer' instead of customerId etc.

* The schema for each and every version should be recorded

* Tenant usage will be tracked based on network consumption and data storage.

***

**Schema Version 1.0**



* tenant_config- (tenant_id),
  brand: {
    name,
    logo_url,
    favicon_url,
    banner_url,
    primary_color,
    secondary_color,
    font_family
  },
  ui_theme: {
    mode,
    accent_color,
    layout_style,
    corner_style
  },
  localization: {
    language,
    timezone,
    currency,
    date_format
  }
  ,features: {
    inventory_module,
    reporting_module,
    supplier_management,
    advanced_pricing
  }, updated_at,created_at,schema_version

* audit_log - (log_id), tenant_id, user_id, username, entity_type,action_type,description,new_values, status,ip_address, user_agent, request_path, request_method,timestamp, schema_version

* tenant- (tenant_id), name, sub_domain, created_at, updated_at, schema_version
* product - (tenant_id, product_id), name, latest_batch_no, remaining_qty, latest_unit_price, created_at, updated_at, schema_version 
* product_batch - (tenant_id, product_id, invoice_no), batch_no, qty, unit_cost, unit_price, exp, created_at, updated_at, schema_version
* invoice - (tenant_id, invoice_no, supplier_id), date, created_at, updated_at, schema_version
* supplier - (tenant_id, supplier_id), name, email, address, contact, created_at, updated_at, schema_version
* user - (tenant_id, username), email, password, role, created_at, updated_at, is_enabled, schema_version
* transaction - (tenant_id, transaction_id), payment_method, gross_amount, discount_amount, net_amount, paid_amount, balance_amount, created_at, updated_at, schema_version
* transaction_item - (tenant_id, transaction_id, product_id), qty, unit_price,created_at, updated_at, schema_version
