# Gherkin
## Example of Gherkin
Feature :Search feature for users  <br>
This feature is very important because it will allow user to filter products.

Scenario:When a user searches, without spelling mistake ,for a product name present in inventory. All the products
with similar name should be displayed.

Given User is on the main page of www.myshopingsite.com .<br>
When User searches for laptops . <br>
Then search page should be updated with the lists of laptops. <br>
 