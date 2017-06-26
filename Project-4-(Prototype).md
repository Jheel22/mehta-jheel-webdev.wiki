1. User to user relations:
There are two types of users Customers and Sellers.
Here the customers can follow the different sellers and also view their profiles.
The sellers can view profile of only those customers who follow them.
Testing - 
Create 2 customer users say bob and alice and 1 seller user say brad. Follow brad after login in as bob. Now when you navigate to brads profile you can see that brad can view bob's profile but cannot view alice's profile. At the same time alice and bob both can view brads profile and it will indicate whether they follow brad or not.

2. User to domain relations:
There are 3 domain objects products, services and reviews. Customers can order products or services or just view them. Also customers can like a product or service and write a review for a product or service. On the other hand sellers can create/edit/delete products.
Testing - 
Create/edit products when logged in as seller than buy, like or write a review for those products when you log in as a customer.

URL to test : https://webdev-project-jheel-mehta.herokuapp.com/