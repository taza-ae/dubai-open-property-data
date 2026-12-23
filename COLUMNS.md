# Columns of the three registers used most

The meanings below are the publisher's, taken from the data catalogue of the [Dubai Data portal](https://data.dubai/) as
published on 24 November 2026 and put in plain words. Only the columns most work needs are listed; each file has more.
Most text columns come in pairs, `_en` and `_ar`, for English and Arabic; only the English one is listed. The number of
columns in each heading is the catalogue's; the downloaded file has one more, `load_timestamp`.

## `transactions` (Real Estate Transactions), 46 columns

| Column | Meaning |
|---|---|
| `transaction_id` | Unique id of the transaction |
| `trans_group_en` | Group of the transaction: Sales, Mortgages or Gifts |
| `procedure_name_en` | Sub-type of the transaction, for example a pre-registration sale, a delayed sale, a mortgage release |
| `instance_date` | Date the transaction was registered |
| `property_type_en` | Main type of the property: Land, Building, Villa or Unit |
| `property_sub_type_en` | Sub-type; for units: apartment, shop, office and so on |
| `property_usage_en` | Use under the zoning authority's rules: residential, commercial, industrial and so on |
| `reg_type_en` | Type of registration: off-plan or existing properties |
| `area_name_en` | Community, as named by Dubai Municipality |
| `building_name_en` | Building name given by the developer; not necessarily the common name |
| `project_number`, `project_name_en` | The developer's project number and name |
| `master_project_en` | Master project |
| `rooms_en` | Number of rooms, as text |
| `has_parking` | Whether the unit has a parking space: 0 no, 1 yes |
| `procedure_area` | Size the transaction was carried out on, in square metres |
| `actual_worth` | Amount of the transaction, in AED |
| `meter_sale_price` | Amount per square metre |
| `rent_value`, `meter_rent_price` | Values used in lease-to-own procedures; not a market rent |
| `nearest_landmark_en`, `nearest_metro_en`, `nearest_mall_en` | Nearest landmark, metro station and mall |
| `no_of_parties_role_1`, `_2`, `_3` | Number of parties in each role (for example sellers, buyers) |

## `rent_contracts` (Rent Contracts, Ejari), 40 columns

| Column | Meaning |
|---|---|
| `contract_id` | Unique id of the contract |
| `contract_reg_type_en` | New contract or renewal (`contract_reg_type_id`: 1 new, 2 renewal) |
| `contract_start_date`, `contract_end_date` | Start and end of the contract |
| `contract_amount` | Amount of the contract, in AED |
| `annual_amount` | Yearly amount, calculated where the contract is not for 12 months |
| `no_of_prop` | Number of properties in the contract |
| `line_number` | Serial number of the property within the contract |
| `is_free_hold` | Whether the property is freehold: 1 yes, 0 no |
| `ejari_bus_property_type_en` | Property type: land, building, unit and so on |
| `ejari_property_type_en` | Sub-type; for units: apartment, shop, office and so on |
| `ejari_property_sub_type_en` | Finer division of the type; for homes, the number of rooms |
| `property_usage_en` | Use under the zoning authority's rules |
| `project_number`, `project_name_en` | The developer's project number and name |
| `area_name_en` | Community, as named by Dubai Municipality |
| `actual_area` | Size of the property; the catalogue does not name the unit |
| `tenant_type_en` | Tenant type. The catalogue gives `tenant_type_id` as 1 person, 2 company or authority; the files hold 0 (Person) and 1 (Authority), and many rows are empty: see [`tenant_type.csv`](https://github.com/taza-ae/dubai-property-codes/blob/main/codes/tenant_type.csv) in dubai-property-codes |
| `nearest_landmark_en`, `nearest_metro_en`, `nearest_mall_en` | Nearest landmark, metro station and mall |

There is no building-name column in this file.

## `oa_service_charges` (Owners Association Service Charges), 19 columns

| Column | Meaning |
|---|---|
| `master_community_name_en` | Master community of the owners' association |
| `property_group_id`, `property_group_name_en` | Id and name of the owners' association |
| `project_id`, `project_name` | Project the association belongs to |
| `usage_name_en` | Usage of the units the charge applies to, for example Residential, Retail, Offices |
| `budget_year` | Year in which the service charges were approved |
| `service_category_name_en` | Category of the cost, for example Maintenance, Insurance, Reserved Fund, Income |
| `service_cost` | The charge for that category, per square foot |
| `management_company_name_en` | Company managing the owners' association |

One association, usage and budget year takes many rows, one for each category.
