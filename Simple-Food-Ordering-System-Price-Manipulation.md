# [Arbitrary Price Manipulation] in [Simple Food Ordering System] <= [v1.0]

**BUG Author:** Kazi Hashibur Rahman  
**Product:** Simple Food Ordering System (SFOS)  
**Vendor:** https://www.sourcecodester.com/  
**Software Link:** https://www.sourcecodester.com/php/15418/simple-food-ordering-system-client-side-phpmysqli-free-source-code.html  

---

**Vulnerability Details**  
**Type:** Arbitrary Price Manipulation  
**Vulnerability Type:** Business Logic Error / Client-Side Price Trust (CWE-602, CWE-840)  
**Severity:** HIGH (CVSS: 8.1)  

**Affected Components / Files:**  

* `cart.php`
* `checkout.php`
* `process_order.php`

---

**Vulnerable Parameters:**

* `item_price` (POST parameter)  
* `quantity` (POST parameter)

**Root Cause**

The application trusts user-supplied pricing information received from the client and uses the `item_price` parameter directly for cart calculations and order processing. The server does not verify the submitted price against the actual product price stored in the database.

A user can intercept the Add-to-Cart request and modify the product price before it reaches the server.
The application accepts the attacker-controlled value and uses it during checkout and order creation.

**Impact**

* Purchase products at arbitrary prices
* Obtain products for free or at heavily discounted prices
* Create orders with negative totals
* Manipulate business transactions and order records
* Corrupt accounting and inventory data

**Description:** The Simple Food Ordering System contains a business logic vulnerability in its shopping cart functionality. The application accepts user-controlled input through the `item_price` parameter and uses this value directly in cart calculations and order processing without validating it against the actual product price stored in the database. An attacker can intercept and modify the request to set arbitrary prices, including zero or negative values. As a result, products can be added to the cart and purchased at attacker-controlled prices, leading to unauthorized discounts, free purchases, negative order totals, and manipulation of order records stored in the database.

## Proof of Concept (PoC)

**1. Add a product to the cart normally.**

Original request:

```http
POST /cart.php HTTP/1.1

item_name=Fries&item_price=50&item_id=2&quantity=1&add=Add+to+Cart
```
<img width="1018" height="576" alt="image" src="https://github.com/user-attachments/assets/711f08b4-b0c1-49df-b98d-688e28ec9698" />

**2. Intercept the request using Burp Suite and modify the price:**

```http
POST /cart.php HTTP/1.1

item_name=Fries&item_price=1&item_id=2&quantity=1&add=Add+to+Cart
```
<img width="1163" height="571" alt="image" src="https://github.com/user-attachments/assets/4078bf74-e3a9-49ba-b344-4ad77b6b3bc3" />

**3. Continue to checkout and place the order.**

**4. Verify that the manipulated price is stored in the database:**

```sql
SELECT * FROM food_orders;
```

Result:  
<img width="876" height="398" alt="image" src="https://github.com/user-attachments/assets/8e54e5e1-d8e9-48fd-b684-67a330caaea4" />


## Suggested Remediation

* Never trust client-supplied product prices
* Retrieve product prices from the database using the product identifier
* Validate all pricing values server-side
* Reject negative or invalid pricing values
* Recalculate cart totals exclusively on the server

## Additional Information

**Refer to:**

* **CWE-602**: Client-Side Enforcement of Server-Side Security
* **CWE-840**: Business Logic Errors
* OWASP Business Logic Vulnerabilities

This vulnerability allows attackers to manipulate product pricing and purchase products at arbitrary costs, directly affecting the integrity of the ordering system.
