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

### 2. Product-Specific Review Filtering

This functionality allows users to view reviews associated with a specific product.

**Starting Point:**  
app/Http/Controllers/ReviewController.php — line 38  

**Related Files:**  
- app/Models/Review.php  
- app/Models/Product.php  
- resources/views/reviews/index.blade.php  

**Description:**  
The functionality starts in the controller when a product ID is received as a parameter. The system retrieves the corresponding product and then queries all reviews associated with that product.  

The reviews are filtered using the product ID and loaded יחד with their related product and user information. The filtered results are then sent to the view, where users can see only the reviews that belong to the selected product.  

This functionality improves user experience by allowing focused navigation and better access to relevant feedback for each product.


### 3. Top 5 Highest-Rated Products

This functionality allows users to view the top 5 products with the highest average rating based on user reviews.

**Starting Point:**

app/Http/Controllers/ProductController.php — (método donde calculas el top, ej: `topRated()` o dentro de `index`)

**Related Files:**

- app/Models/Product.php
- app/Models/Review.php
- app/Http/Controllers/ProductController.php  
- resources/views/product/index.blade.php 

**Description:**

The functionality starts in the controller, where the system calculates the average rating for each product based on its associated reviews.

Using Eloquent, the system performs an aggregation (e.g., `AVG(score)`) grouped by product, allowing it to determine which products have the highest ratings. The products are then ordered in descending order based on their average score.

After sorting, only the top 5 products are selected. These results are sent to the view, where they are displayed to the user as the highest-rated products.

This functionality enhances user experience by highlighting the best-rated products, helping users make better decisions and quickly identify popular or highly recommended items.



### 4. Order PDF Download

This functionality allows users to download a PDF file containing the details of a specific order.

**Starting Point:**

app/Http/Controllers/OrderController.php — método `pdf($id)`

**Related Files:**

- routes/web.php — ruta `order.pdf`  
- app/Http/Controllers/OrderController.php 
- app/Interfaces/PdfGenerator.php 
- app/Services/OrderPdfService.php 
- app/Providers/PdfServiceProvider.php 
- config/providers.php
- resources/views/orders/show.blade.php 
- resources/views/orders/pdf.blade.php

**Description:**

The functionality starts when the user clicks the "Download PDF" button in the order detail view. This action triggers a request to a specific route that includes the order ID as a parameter.

The request is handled in the controller, where the system retrieves the corresponding order from the database. Then, using dependency injection, the controller calls a PDF generation service defined through an interface (`PdfGenerator`).

The concrete implementation of this interface (`OrderPdfService`) uses the DomPDF library to generate the PDF. It loads a Blade view (`orders.pdf`) containing the order information and renders it as a PDF document.

Once generated, the PDF is returned as a response with the appropriate headers (`application/pdf`), allowing the browser to display or download the file.

This functionality follows the Dependency Inversion Principle by decoupling the controller from the PDF generation logic, improving maintainability and scalability of the system.