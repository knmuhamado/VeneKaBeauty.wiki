### 1. Product Search and Category Filtering

This functionality allows users to search for products by name and filter them by selected categories within the same interface.

**Starting Point:**  
app/Http/Controllers/ProductController.php — line 18  

**Related Files:**  
- app/Http/Requests/SearchProductRequest.php  
- app/Models/Product.php — scopeFilterByName  
- app/Models/Product.php — scopeFilterByCategories  
- app/Services/ProductService.php — prepareCategoriesWithSelection  
- resources/views/product/index.blade.php  

**Description:**  
The functionality starts in the controller, specifically at the point where the validated request data begins to be processed (line 18). From this point, the system extracts the search query and selected category IDs, and builds a dynamic query using Eloquent.  

If a search term is provided, the system applies a name filter using a query scope. If category filters are selected, it applies a category filter. These filters can be used independently or combined.  

The final result is retrieved and sent to the view along with the selected filters and category data. A service is used to prepare category information with selection state, ensuring proper separation of responsibilities.