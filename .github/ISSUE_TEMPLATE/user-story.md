---
name: User Story
about: This template is for creating user stories.
title: ''
labels: ''
assignees: ''
---

** 1. Need the ability to create a product in the catalog **
**As a** user administrator
 **I need** the ability to create a product in the catalog
 **So that** new products can be added and made available to users
   
 ### Details and Assumptions
 * A product has at minimum an ID, name, description, and price
 * Only authorized users can create products
 * Product data is stored persistently
   
 ### Acceptance Criteria  
   
 ```gherkin

Given I am an authorized user
When I submit valid product details
Then the product is saved in the catalog and assigned a unique ID

 ```
** 2. Need the ability to retrieve a product from the catalog **
**As a** user
**I need** the ability to retrieve a product from the catalog
**So that** I can view detailed information about a specific product

### Details and Assumptions
* Products are retrieved using a unique identifier
* If the product does not exist, an error is returned

### Acceptance Criteria  

```gherkin
Given a product exists in the catalog
When I request the product by its ID
Then the product details are returned successfully
```
** 3. Need the ability to update  a product in the catalog **

**As a** user administrator
 **I need** the ability to update a product in the catalog
 **So that** product information stays accurate and up to date
   
 ### Details and Assumptions
 * Only authorized users can update products
 *  Updates overwrite existing product data
   
 ### Acceptance Criteria  
   
 ```gherkin

Given a product exists in the catalog
When I submit updated product information
Then the product details are updated successfully

 ```
** 4. Need the ability to delete  a product in the catalog **
**As a** user administrator
 **I need** the ability to delete a product from the catalog
 **So that** discontinued or invalid products are removed
   
 ### Details and Assumptions
 * Only authorized users can delete products
 * Deleted products are no longer retrievable
   
 ### Acceptance Criteria  
   
 ```gherkin
 
Given a product exists in the catalog
When I delete the product
Then the product is removed and cannot be retrieved

 ```
** 5. Need the ability to like  a product in the catalog **
**As a** user
 **I need** the ability to like a product
 **So that** I can express positive feedback on products I enjoy
   
 ### Details and Assumptions
 * Each like is associated with a product
 * A user can like a product only once
   
 ### Acceptance Criteria  
   
 ```gherkin
 
Given a product exists in the catalog
When I like the product
Then the product’s like count increases by one

 ```
** 6. Need the ability to dislike  a product in the catalog **
**As a** user
 **I need**the ability to dislike a product
 **So that** I can express negative feedback on products
   
 ### Details and Assumptions
* Each dislike is associated with a product
* A user can dislike a product only once
   
 ### Acceptance Criteria  
   
 ```gherkin
 
Given a product exists in the catalog
When I dislike the product
Then the product’s dislike count increases by one
 
 ```

** 7. Need the ability to list  all products in the catalog **
**As a** user
 **I need** the ability to list all products in the catalog
 **So that** I can browse available products
   
 ### Details and Assumptions
* Products are returned in a consistent format
* Pagination may be applied for large catalogs
   
 ### Acceptance Criteria  
   
 ```gherkin
 
Given products exist in the catalog
When I request the product list
Then all products are returned successfully
 
 ```

** 8. Need the ability to query a subset of products in the catalog **
**As a** user
 **I need** the ability to query a subset of products
 **So that** I can find products matching specific criteria
   
 ### Details and Assumptions
 * Queries may include filters such as name, price, or category
 * Only matching products are returned
   
 ### Acceptance Criteria  
   
 ```gherkin

 Given products exist in the catalog
When I query products using specific filters
Then only products matching the criteria are returned

 ```

** 9. Must be hosted in the cloud **
**As a** system administrator
 **I need** the application to be hosted in the cloud
 **So that** it is scalable, reliable and publicly accessible
   
 ### Details and Assumptions
 * The application is deployed on IBM cloud
   
 ### Acceptance Criteria  
   
 ```gherkin

 Given the application is deployed
When I access the cloud endpoint
Then the application responds successfully

 ```

** 10. Must hahve automation to deploy new changes to the cloud **
**As a** DevOps engineer
 **I need** automated deployment for new changes
 **So that** updates can be released quickly and consistently
   
 ### Details and Assumptions
 * A CI/CD pipeline is configured
 * Deployments trigger automatically on main branch changes
   
 ### Acceptance Criteria  
   
 ```gherkin

 Given new code is merged into the main branch
When the pipeline runs
Then the application is automatically deployed to the cloud

 ```


