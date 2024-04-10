# TRIP DESIGNER

**1.1 QUOTING**
- Access role: All
- Itinerary with status Active
- CRUD Itinerary
- Import Itinerary

**1.2 CONCIERGE**
- Access role: All
- Itinerary with status Concierge
- Show, Edit, Delete Itinerary
- Move to Quoting

**1.3 TRAVELLED**
- Access role: All
- Itinerary with status Completed
- Show, Edit, Delete Itinerary
- Move to Quoting

**1.4 ARCHIVED**
- Access role: All
- Itinerary with status Archived
- Show, Edit, Delete Itinerary
- Move to Quoting 

**File included:**

Controller: 
- app/Http/Controllers/ItineraryController.php

Model: 
- app/Models/Itinerary.php
- app/Models/ItineraryBlock.php
- app/Models/ItineraryCosts.php
- app/Models/ItineraryDetail.php
- app/Models/ItineraryDetailVersion.php
- app/Models/ItineraryPage.php

View: 
- resources/views/ itineraries 

# REPOSITORY

## 2.1 Content

**2.1.1 Property**
- Access role: All
- Master data: CRUD property
- Data used when selecting Accommodation in tab3(detail) itinerary
- Data used when selecting product in tab2(trip costing) itinerary

**2.1.2 Area**
- Access role: All
- Master data: CRUD Area
- Data used when selecting transfers, flights and Activities in tab3 (detail) itinerary
- Data used when selecting product in tab2(trip costing) itinerary

**2.1.3 Activity**
- Access role: All
- Master data: CRUD Activity
- Data used when selecting transfers, flights and Activities in tab3 (detail) itinerary
- Data used when selecting add standard pages to itinerary in tab3 (detail) itinerary	

**2.1.4 Miscellaneous**
- Access role: All
- Master data: CRUD Miscellaneous
- Data used when selecting add standard pages to itinerary in tab3 (detail) itinerary
	
**2.1.5 About us**
- Access role: All
- Master data: CRUD About us
- Data used when selecting add standard pages to itinerary in tab3 (detail) itinerary	

**2.1.6 Introductory notes**
- Access role: All
- Master data: Introductory notes
- Data used when selecting add standard pages to itinerary in tab3 (detail) itinerary

**2.1.7 Pre travel information**
- Access role: All
- Master data: pre travel information
- Data used when selecting add standard pages to itinerary in tab3 (detail) itinerary 

**File included:**

Controller: 
- app/Http/Controllers/ContentController.php

Model: 
- app/Models/Content.php
- app/Models/ContentType.php
- app/Models/ContentRoom.php
- app/Models/ContentBlock.php
- app/Models/ContentPage.php
- app/Models/ContentRoomMedia.php

View: 
- resources/views/content_details
- resources/views/content_pages
- resources/views/content_rooms
- resources/views/content_types
- resources/views/contents

## 2.2 Currency

**2.2.1 Currencies**
- Access role: Supper Admin, Admin
- Master data base currency: CRUD

**File included:**

Controller: 
- app/Http/Controllers/CurrencyController.php

Model: 
- app/Models/Currency.php

View: 
- resources/views/currencies/create.blade.php
- resources/views/currencies/edit.blade.php
- resources/views/currencies/index.blade.php

**2.2.2 Conversion rate**
- Access role: Supper Admin, Admin
- Master data conversion rate from base currency: CRUD

**File included:**

Controller: 
- app/Http/Controllers/ConversionRateController.php

Model: 
- app/Models/ConversionRate.php

View: 
- resources/views/conversion_rates/create.blade.php
- resources/views/conversion_rates/edit.blade.php
- resources/views/conversion_rates/index.blade.php

**2.3 Cost Template**
- Access role: Supper Admin, Admin
- Master data cost template: CRUD 
- Data used when selecting pricing template in tab 4 (customer pricing) itinerary

**File included:**
Controller: 
- app/Http/Controllers/ItineraryCostsController.php

Model: 
- app/Models/ItineraryCosts.php

View: 
- resources/views/itineraries_costs/create.blade.php
- resources/views/itineraries_costs/edit.blade.php
- resources/views/itineraries_costs/index.blade.php
- resources/views/itineraries_costs/template_create.blade.php
- resources/views/itineraries_costs/template_create_content.blade.php
- resources/views/itineraries_costs/template_edit.blade.php
- resources/views/itineraries_costs/template_edit_content.blade.php

**2.4 Supplier**
- Access role: Supper Admin, Admin
- Master data supplier: show supplier and get data from hubspot
- Used in content creation screens, selecting suppliers for each content
- Data used when choosing a supplier in tab2(trip costing) itinerary

**File included:**

Controller: 
- app/Http/Controllers/SupplierController.php

Model: 
- app/Models/Supplier.php

View: 
- resources/views/suppliers/index.blade.php

**2.5 Category**
- Access role:  Supper Admin, Admin
- Master data category: CRUD category
- Data used when selecting category in tab2(trip costing) itinerary

**File included:**
Controller: 
- app/Http/Controllers/CategoryController.php

Model: 
- app/Models/Category.php

View: 
- resources/views/categories/index.blade.php

**2.6 Itinerary Template**
- Access role:  Supper Admin, Admin
- Master data Itinerary Template: CRUD
- Data used when choosing template itinerary in tab5(itinerary) itinerary

**File included:**

Controller: 
- app/Http/Controllers/StandardTemplateController.php

Model: 
- app/Models/StandardTemplate.php

View: 
- resources/views/standard_templates/create.blade.php
- resources/views/standard_templates/create_content.blade.php
- resources/views/standard_templates/edit_content.blade.php
- resources/views/standard_templates/edit.blade.php
- resources/views/standard_templates/index.blade.php

# ADMIN

# 3.1 General
- Access role:  Supper Admin, Admin
- Statistics on the number of: users online, users, itineraries, property, area, activity, miscellaneous, About us, Introductory notes, Pre travel Information, The best of some great place.

**File included:**
Controller: 
- app/Http/Controllers/DashboardController.php

View: 
- resources/views/pages/dashboard.blade.php

# 3.2 Users
- Access role:  Supper Admin, Admin
- Master data user: CRUD, active or block user

**File included:**
Controller: 
- app/Http/Controllers/UserController.php

Model: 
- app/Models/User.php

View: 
- resources/views/users/create.blade.php
- resources/views/users/edit.blade.php
- resources/views/users/index.blade.php

**3.3 Roles & Permissions**
- Access role:  Supper Admin
- Master data role: CRUD role, config permission for role

File included:

Controller: 
- app/Http/Controllers/RoleController.php

View: 
- resources/views/roles/create.blade.php
- resources/views/roles/edit.blade.php
- resources/views/roles/edit.blade.php

**3.4 Logs**
- Access role: All
- Log activity: Logs CRUD operations of the Itinerary and Content modules
- Allows deleting and viewing logs.

**File included:**

Controller: 
- app/Http/Controllers/LogController.php

Model:
- app/Models/Log.php

View: 
- resources/views/logs/index.blade.php

**3.5 Deal Allocation**
- Access role: Super Admin, role DealAllocation
- Master data: 
- Handle account user from Phoenix (Connect/Disconnect with HubSpot API, setup max deal assign a day, setup score with each country).
- List allocation history.
- Setting time auto-allocation
- Handle auto-allocation with job.
- Handle updating the number of assigned deals to 0 when the new date passes
	
**File included:**

Controller:
- app/Http/Controllers/AllocationUserController.php

Command:
- app/Console/Commands/GetAllDealWithStatusIsUnallocated.php
- app/Console/Commands/GetTotalDeal.php
- app/Console/Commands/ResetNumberDealAssignedInDay.php

Jobs:
- app/Jobs/AssignDealToOwnerJob.php
- app/Jobs/UpdateTotalDealForOwnerJob.php

Model:
- app/Models/ListUserConnectedHubSpot.php
- app/Models/ListDealUnAllocation.php
- app/Models/ListScoreInCountriesByUser.php
- app/Models/DealUpdateHistory.php
- app/Models/SettingPanel.php

View:
- resources/views/allocation_user/list.blade.php
- resources/views/allocation_user/edit.blade.php
- resources/views/allocation_user/edit-score-by-user.blade.php
- resources/views/allocation_user/history.blade.php
- resources/views/allocation_user/setting-panel.blade.php
