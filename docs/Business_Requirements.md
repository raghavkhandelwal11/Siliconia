<!-- Markdown copy of Business_Requirements.docx, for reading and searching here. The Word file is the signed version. -->

**SILICONICS**

Business Requirements Document

------------------------------------------------------------------------

An electronics marketplace for popular brands and Made in India products, with member launch discounts, Electrons rewards and trusted reviews from creators, promoters and buyers.

| **Document details** |  |
|:---|:---|
| Document | Business Requirements Document (BRD) |
| Project | Siliconics |
| Version | 1.2 (Draft) |
| Date | 23 November 2026 |
| Status | Draft, updated with client decisions; awaiting sign-off |
| Intended readers | Client, project manager and other non-technical stakeholders |
| Based on | Problem Statement; Functional Requirements Checklist; Non Functional Requirements (November 2026); client decisions of 23 November 2026 |

# 1. About this document

## 1.1 Purpose

This document describes, in plain language, **what Siliconics must do for the business and why**. It is the shared reference for the client and the project manager when agreeing scope, checking progress and accepting the finished platform.

## 1.2 What this document covers, and what it does not

It covers the business idea, the people who will use Siliconics, the rules of the business (membership, rewards, discounts, payments) and the outcomes each feature must deliver.

It deliberately does **not** describe technology, screen designs, hosting or other technical choices. Those live in separate technical documents that can change over time. **If a technical decision changes, this document should stay the same.** It changes only when the business itself changes.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr>
<td><p><strong>How to read the requirements</strong></p>
<p>Each requirement has an ID such as <strong>BR-MEM-02</strong> (BR = business requirement, MEM = the area, 02 = the number). IDs never get reused, so they can be quoted safely in emails, meetings and acceptance checks.</p>
<p><strong>Priority:</strong> Must = required for launch · Should = expected, but launch could go ahead without it · Could = nice to have.</p>
<p><strong>Source:</strong> PS = Problem Statement · FR = Functional Requirements Checklist · NFR = Non Functional Requirements · CD = client decision of 23 November 2026 · Assumed = a reasonable assumption that the client should confirm.</p></td>
</tr>
</tbody>
</table>

## 1.3 How this document is changed

Any change is agreed between the client and the project manager, recorded in the change history (section 13) and given a new version number. Open questions that the client answers (section 12) are written back into the relevant requirement.

# 2. Project overview

## 2.1 Vision

|  |
|----|
| Siliconics is an online electronics store where people can buy the best popular and local electronics with confidence, guided by honest reviews from tech creators, promoters and fellow buyers, while small Made in India startups get a fair stage to reach customers. |

## 2.2 The problem

- In fast-growing markets there is a large gap between the supply of electronic products and the demand for them.

- Established online stores offer plenty of variety, but mainly favour popular brands. Local startups with good products struggle to find a marketplace and to be noticed.

- Buyers find it hard to judge a product, especially a new local one, before they buy it.

- Entrepreneurs get little structured feedback from experts and customers on their products.

## 2.3 The solution in five ideas

| **Idea** | **What it means** |
|:---|:---|
| 1\. One store, popular and local | All kinds of electronic gadgets and tools, with popular brands and Made in India products both available and featured. |
| 2\. Electra Membership | A yearly membership (₹650) that unlocks exclusive launch deals: limited stock of new local products at 80% off, first come first served, plus better rewards and cash on delivery. |
| 3\. Electrons rewards | Reward points (1 Electron = ₹1) earned on purchases and spent on later purchases or on the membership itself. |
| 4\. Trusted reviews ecosystem | Approved content creators review and rate products, verified promoters back the products they have invested in, and buyers rate, review and agree or disagree with creators. |
| 5\. Feedback loop for makers | Entrepreneurs get feedback from experts and customers to improve their products. |

## 2.4 Business goals

| **Goal** | **Description** |
|:---|:---|
| G1 | Give buyers variety and quality across the best popular and local electronics. |
| G2 | Make people aware of Made in India products and help small startups with great vision find customers. |
| G3 | Help buyers decide with confidence through reviews from creators, promoters and other buyers. |
| G4 | Give entrepreneurs useful feedback from experts and customers. |
| G5 | Build loyalty and repeat purchases through Electra Membership and Electrons. |
| G6 | Grow a community of creators and promoters around the products on the platform. |

## 2.5 How Siliconics makes money

| **Source of income** | **How it works** |
|:---|:---|
| Commission on sales | Siliconics keeps a commission (a percentage) on every sale made by a seller. The rest is paid to the seller. |
| Electra Membership | Members pay ₹650 a year. |
| Launch stock | Siliconics buys a limited number of each new launch product from the seller at a discount and resells it, always planned to make at least 4% profit (section 6.5). |

*The commission percentage for each product category is still to be agreed (section 12).*

## 2.6 Measuring success

The source documents do not set business targets. The measures below are suggestions for the client and project manager to agree on; the target numbers are left open on purpose.

| **Goal** | **Suggested measure** | **Target** |
|:---|:---|:---|
| G1, G2 | Share of sales coming from local (Made in India) products | To be agreed |
| G2 | Percentage of launch-deal stock sold during each launch | To be agreed |
| G3 | Share of orders for products that have at least one creator review | To be agreed |
| G4 | Number of buyer feedback items sent to manufacturers each month | To be agreed |
| G5 | Number of active Electra Members, and how many renew each year | To be agreed |
| G5 | Repeat purchase rate of buyers | To be agreed |
| G6 | Number of approved creators and verified promoters | To be agreed |

# 3. Scope

## 3.1 In scope

- An online store selling all kinds of electronic gadgets and tools, popular and local, as a **website that works on phones, tablets and computers**.

- Five kinds of users: Buyer, Seller, Promoter, Creator and Admin.

- Electra Membership, member launch discounts and the Electrons rewards programme.

- Product pages that show different information and actions to buyers, promoters and creators.

- Creator reviews, promoter backing, buyer reviews with photos, and agree or disagree on creator reviews.

- Checkout with UPI, credit card, net banking, Electrons, and cash on delivery for members.

- Order tracking, simple issue raising and issue tracking.

- Seller registration and product listing; automatic verified tag for companies.

- Products of the week, recommendations, and similar or related products.

- Feedback from buyers to manufacturers.

- Legal terms and platform rules for creators, promoters and sellers.

- An admin-only health monitor that continuously checks the live platform.

- Notifications by email, SMS, WhatsApp and inside the website.

## 3.2 Out of scope

- **EMI or instalment payments.** Not offered (FR).

- **Mobile apps** (Android and iOS). Not in the first version; they may come later (CD).

- **Technical design** (technology, hosting, architecture). Covered in separate technical documents.

Anything not listed in section 3.1 should be treated as out of scope until the client and project manager agree to add it.

# 4. Who uses Siliconics

## 4.1 The five user types

| **User type** | **Who they are** | **What they want** | **Main things they can do** |
|:---|:---|:---|:---|
| Buyer | Anyone shopping for electronics. A buyer may also be an Electra Member. | Good products at fair prices, honest opinions before buying, rewards. | Browse, add to cart and wishlist, buy, track orders, raise issues, review, rate, agree or disagree with creators, give feedback to makers, earn and spend Electrons. |
| Seller | A company or individual selling products, registered with valid documents. | A marketplace to reach customers, visibility for new launches, feedback. | Register, list products, describe the company, receive feedback, optionally reward promoters. |
| Promoter | An investor in a startup whose product is listed. Can be a person or an established company. | To back and promote the products they have invested in. | Sign up, get verified, promote products, appear under "Promoted by". |
| Creator | A credible influencer on YouTube, Instagram, Telegram or similar platforms. | Products to review, an audience, rewards for helpful reviews. | Sign up, accept terms, get approved, request product demos, post reviews and ratings, earn Electrons. |
| Admin | The Siliconics team, with at most 3 admin accounts. | A trustworthy, healthy, well-run platform. | Approve creators, verify promoters and sellers, look after the platform, view the health monitor, and view the platform as any other user type to help users. |

|  |
|----|
| **One account, one role.** Each account belongs to one user type only. Someone who wants a second role, for example a buyer who also wants to sell, registers a separate account for it. Only admins can switch between views of different user types (CD). |

## 4.2 Kinds of buyer

| **Buyer type** | **What they can do** |
|:---|:---|
| Visitor (not signed in) | Browse everything and add products to the cart. Must sign in before buying. |
| Signed-in buyer | Everything a visitor can do, plus buy, track orders and issues, review, and earn Electrons at the standard rate (0.5% on purchases of ₹2,500 or more). |
| Electra Member | Everything a signed-in buyer can do, plus member launch deals at 80% off, a higher Electrons rate (2% on purchases of ₹800 or more) and cash on delivery for orders below ₹8,000. Membership renews automatically each year unless turned off. |

## 4.3 Other stakeholders

- **The client:** owner of the Siliconics business and final approver of this document.

- **The project manager:** owns delivery, scope and this document's upkeep.

- **Payment and delivery partners:** the services that take payments and deliver orders.

# 5. Key terms

| **Term** | **Meaning** |
|:---|:---|
| Siliconics | The name of the platform. |
| Electra Member | A buyer who has paid the yearly membership fee of ₹650. "Electra Membership" is the subscription; it renews automatically unless the member turns it off. |
| Electrons | Siliconics reward points. 1 Electron = ₹1 when spent. Earned Electrons are "pending" until the return window closes, then usable for 12 months. |
| Local product | A Made in India product, often from a small startup. |
| Launch stock | The limited number of units of a new launch product that Siliconics buys from the seller at a discount. |
| Member launch deal | Part of the launch stock sold to Electra Members at 80% off, first come first served; the rest of the launch stock is sold at the normal price. (Working name.) |
| Commission | The share of each seller sale that Siliconics keeps. |
| Return window | The 7 days after delivery during which a buyer can return or replace an item. |
| Promoter | A verified investor (person or company) in a startup, who promotes that startup's products. |
| Creator | An approved social media influencer who reviews and rates products. |
| Creator review | A review and rating posted by a creator. Buyers can agree (thumbs up) or disagree (thumbs down) with it. |
| Buyer review | A review, rating and optional photos posted by a buyer after purchase. |
| Product demo | A request by a creator to receive a product for unboxing, review and rating. |
| Verified company | A seller company that automatically gets a verified tag once its yearly sales pass ₹4,00,000. |
| Products of the week | The best products of the week, chosen from sales and reviews. |
| Issue | A problem a buyer raises about an order, such as a fault or a missing item. |
| COD | Cash on delivery: paying in cash when the order arrives. |

# 6. Business requirements

Requirements are grouped by business area. Each one describes an outcome the platform must deliver, not how it will be built.

## 6.1 Product range (CAT)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-CAT-01 | Siliconics sells all kinds of electronic gadgets and tools. | Must | PS |
| BR-CAT-02 | Both popular and local products are available and featured on the platform. | Must | FR |
| BR-CAT-03 | New local (Made in India) products can be launched exclusively on Siliconics. | Must | PS |
| BR-CAT-04 | Every product listing carries the information buyers need to decide: name, model and main specifications, company, original and discounted price, stock left, description, warranty and replacement conditions. | Must | FR |

## 6.2 Home page, browsing and accounts (ACC)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-ACC-01 | The home page presents all the main features of Siliconics and shows recommended products. | Must | FR |
| BR-ACC-02 | The home page highlights "For Content Creators" and "For Promoters" sections explaining how to collaborate, review and rate products, and what they gain from it. | Must | FR |
| BR-ACC-03 | Anyone can browse products and add them to a cart without signing in. | Must | FR |
| BR-ACC-04 | Buyers must sign in before making any purchase. | Must | FR |
| BR-ACC-05 | Buyers can save products to a wishlist. | Must | FR |
| BR-ACC-06 | Products added to the cart before signing in are still in the cart after signing in. | Should | Assumed |
| BR-ACC-07 | Every account is one of five user types: Buyer, Seller, Promoter, Creator or Admin, and has **only one** of them. A person who wants another role registers a separate account. | Must | FR, CD |
| BR-ACC-08 | People sign up and sign in mainly with their **mobile number and a one-time code (OTP)**, shown as the main, highlighted option. Signing up with a **Google account** is offered as a second option. | Must | CD |
| BR-ACC-09 | There can be **at most 3 admin accounts**. | Must | CD |
| BR-ACC-10 | After signing in, an admin can switch to the view of any other user type (Buyer, Seller, Promoter or Creator) to help users and check features. Everything an admin does is recorded. | Must | CD |

## 6.3 Product page (PDP)

When someone opens a product, what they see depends on who they are. The table below lists each item and who sees it.

| **Information or action** | **Buyer** | **Promoter** | **Creator** |
|:---|:--:|:--:|:--:|
| Product name | Yes | Yes | Yes |
| Model name with main specifications | Yes | Yes | Yes |
| Company name, with verified tag if earned | Yes | Yes | Yes |
| Discounted price shown next to original price | Yes | Yes | Yes |
| "Buy with 80% discount" button during a member launch deal | Members only | – | – |
| Number of items left in stock | Yes | – | – |
| Buy, Add to cart and Wishlist buttons | Yes | – | – |
| Electrons the buyer will earn on this purchase | Yes | – | – |
| Promote button | – | Yes | – |
| Request product demo (for unboxing, review and rating) | – | – | Yes |
| Add review | – | – | Yes |
| Product description | Yes | Yes | Yes |
| Warranty and replacement conditions | Yes | Yes | Yes |
| Promoted by | Yes | Yes | Yes |
| Creator reviews and ratings, with agree / disagree | Yes | Yes | Yes |
| Buyer reviews, ratings and photos | Yes | Yes | Yes |
| About the company (description, website, LinkedIn, YouTube and other links) | Yes | Yes | Yes |
| Similar and related products buyers like | Yes | Yes | Yes |

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-PDP-01 | Each user type sees the product information and actions listed in the table above. | Must | FR |
| BR-PDP-02 | Promoters, creator reviews and buyer reviews of a product are clearly visible, sorted and presented in a calm, organised way so that buyers are not overwhelmed with information all at once. | Must | FR |
| BR-PDP-03 | Buyers see how many Electrons they will earn if they buy the product. | Must | FR |
| BR-PDP-04 | Buyers see how many items are left in stock. | Must | FR |
| BR-PDP-05 | Each product shows similar and related products that buyers like to purchase. | Must | FR |

## 6.4 Electra Membership (MEM)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-MEM-01 | Siliconics offers a paid yearly membership called **Electra Membership**; members are called **Electra Members**. | Must | FR |
| BR-MEM-02 | The membership costs **₹650 per year**. | Must | FR |
| BR-MEM-03 | Buyers can buy or extend the membership using Electrons, fully or in part. | Must | FR |
| BR-MEM-04 | Members get access to member launch deals (section 6.5). | Must | PS, FR |
| BR-MEM-05 | Members earn Electrons at the higher member rate (section 6.6). | Must | FR |
| BR-MEM-06 | Only members can choose cash on delivery (section 6.7). | Must | FR |
| BR-MEM-07 | Membership **renews automatically** each year using the member's saved payment method, unless the member turns automatic renewal off. Members can turn it off at any time and are reminded before each renewal payment. | Must | CD |

## 6.5 Member launch deals (LAU)

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr>
<td><p><strong>Why this exists:</strong> the heavy discount makes people aware of local products and helps small startups with great vision get their first customers (PS).</p>
<p><strong>How it works (CD):</strong> Siliconics buys a limited number of units of the new product from the seller at a discount, for marketing. Part of that stock is sold to Electra Members at 80% off and the rest at the normal price, so that Siliconics still makes at least 4% profit. Once this launch stock is sold, the product keeps selling at the normal price through the seller.</p></td>
</tr>
</tbody>
</table>

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-LAU-01 | When a new local product launches exclusively on Siliconics, part of a limited launch stock is offered to Electra Members at **80% off**. | Must | PS, FR, CD |
| BR-LAU-02 | Launch-deal units are sold **first come, first served**. | Must | PS |
| BR-LAU-03 | During a launch deal, members see a **"Buy with 80% discount"** button instead of the normal price. | Must | FR |
| BR-LAU-04 | When all launch-deal units are sold, the product shows **"All items on discount were purchased"** and the Buy and Add to cart buttons are disabled. | Must | FR |
| BR-LAU-05 | The Buy and Add to cart buttons come back when new stock arrives for sale at the normal selling price. | Must | FR |
| BR-LAU-06 | No more units are sold at the launch discount than were set aside for the deal, even when very many members try to buy at the same moment. | Must | Assumed |
| BR-LAU-07 | The platform stays available and responsive during the rush of a product launch. | Must | NFR |
| BR-LAU-08 | Siliconics buys the **launch stock** (a limited number of units) from the seller at an agreed discount. | Must | CD |
| BR-LAU-09 | The number of units sold at 80% off is the **largest number that still gives Siliconics at least 4% profit** on what it paid for the launch stock. The remaining launch units are sold at the normal price. | Must | CD |
| BR-LAU-10 | For each launch, the **seller sets the maximum number** of discounted units one member can buy. | Must | CD |
| BR-LAU-11 | After all the launch stock is sold, the product continues to sell at the normal price from the seller's own stock. | Must | CD |

### Worked example (from the client)

| **Step** | **Value** |
|:---|:---|
| Launch stock bought | 20 phones at ₹14,000 each (normal price ₹20,000, seller gives 30% off) = ₹2,80,000 |
| Sales needed for at least 4% profit | ₹2,80,000 + 4% = ₹2,91,200 or more |
| Price at 80% off | ₹4,000 |
| Largest number of discounted units | **6** (7 would leave only 2.86% profit) |
| Plan | **6 phones at ₹4,000** for members and **14 phones at ₹20,000** |
| Result | Sales ₹3,04,000, profit ₹24,000 (8.57%) |

## 6.6 Electrons rewards (REW)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-REW-01 | Reward points are called **Electrons**. **1 Electron = ₹1.** | Must | FR |
| BR-REW-02 | Members and non-members both earn Electrons when they buy. | Must | FR |
| BR-REW-03 | **Non-members** earn **0.5%** of the purchase value in Electrons on purchases of **₹2,500 or more**, rounded up to a whole Electron. | Must | FR |
| BR-REW-04 | **Electra Members** earn **2%** of the purchase value in Electrons on purchases of **₹800 or more**. | Must | FR |
| BR-REW-05 | Electrons earned on a purchase show as **pending** and become **usable once the 7-day return window has closed**. If the item is cancelled or returned, those Electrons are removed. | Must | FR, CD |
| BR-REW-06 | There is no minimum for spending Electrons. At checkout a buyer can use them for a partial discount or to pay for the whole order. | Must | PS, FR |
| BR-REW-07 | Electrons can be used to buy or extend Electra Membership. | Must | FR |
| BR-REW-08 | Creators earn Electrons for helpful reviews (section 6.10), and sellers may give Electrons to promoters (section 6.11). | Must | FR |
| BR-REW-09 | Electrons **expire 12 months after they become usable**. Users are reminded before their Electrons expire. | Must | CD |

### Worked examples

| **Buyer** | **Purchase value** | **Electrons earned** | **Why** |
|:---|:---|:--:|:---|
| Non-member | ₹2,000 | 0 | Below the ₹2,500 minimum |
| Non-member | ₹2,500 | 13 | 0.5% = 12.5, rounded up |
| Non-member | ₹10,000 | 50 | 0.5% of ₹10,000 |
| Electra Member | ₹700 | 0 | Below the ₹800 minimum |
| Electra Member | ₹800 | 16 | 2% of ₹800 |
| Electra Member | ₹1,20,000 (laptop) | 2,400 | 2% of ₹1,20,000 (example from FR) |

*In every example, the Electrons stay pending until the 7-day return window closes, and then can be used for 12 months.*

## 6.7 Checkout and payments (PAY)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-PAY-01 | Buyers can pay by **UPI, credit card or net banking**. | Must | FR |
| BR-PAY-02 | Buyers can use Electrons together with, or instead of, the payment methods above. | Must | FR |
| BR-PAY-03 | **Cash on delivery** is available **only to Electra Members** and **only for orders below ₹8,000**. | Must | FR |
| BR-PAY-04 | EMI (instalment) payments are **not** offered. | Must | FR |
| BR-PAY-05 | Refunds go back to the original payment method. Any part paid with Electrons is returned as Electrons. | Must | CD |

## 6.8 Orders, issues and support (ORD)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-ORD-01 | Buyers can track the status of their orders clearly and without confusion. | Must | FR |
| BR-ORD-02 | Raising an issue about an order is short and easy. | Must | FR |
| BR-ORD-03 | Buyers can track the status of the issues they raised clearly and without confusion. | Must | FR |
| BR-ORD-04 | Warranty and replacement conditions are visible before purchase. | Must | FR |
| BR-ORD-05 | Buyers can **return or replace** an item within **7 days of delivery**. | Must | CD |

## 6.9 Buyer reviews and feedback (REV)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-REV-01 | After a purchase, buyers can rate and review the product and add photos. | Must | PS, FR |
| BR-REV-02 | Buyers can agree (thumbs up) or disagree (thumbs down) with each creator review. | Must | FR |
| BR-REV-03 | Buyers can send product feedback to the manufacturer. | Should | PS |

## 6.10 Creator programme (CRE)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-CRE-01 | Credible influencers from YouTube, Instagram, Telegram and similar platforms can sign up as creators. | Must | PS, FR |
| BR-CRE-02 | Creators must meet minimum criteria to join: **at least 5,000 followers or subscribers** on one platform, active in the last 3 months, with tech-related content. The Siliconics team makes the final decision. | Must | PS, CD |
| BR-CRE-03 | Creators must read and accept the terms, compliance rules and conditions when signing up. | Must | FR |
| BR-CRE-04 | As the final step of registration, the Siliconics team checks and approves each creator. | Must | FR |
| BR-CRE-05 | Creators can request a product demo for unboxing, review and rating. | Must | FR |
| BR-CRE-06 | Creators can post reviews and ratings on products. | Must | FR |
| BR-CRE-07 | Creators earn Electrons based on how many buyers agree with their reviews and ratings. | Must | FR |
| BR-CRE-08 | A product can have several creators. Each product has a **creator reward pool** of Electrons, shared among its creators according to how many buyers agreed with each review, with **earlier reviews getting a bigger share**. | Must | FR, CD |
| BR-CRE-09 | Creators can **convert their Electrons into money** paid to their bank account (1 Electron = ₹1): **minimum ₹250** per request, paid **weekly**, once their identity and bank details have been verified. | Must | CD |

## 6.11 Promoter programme (PRO)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-PRO-01 | Investors in a startup can sign up as promoters. A promoter can be a person or an established company. | Must | FR |
| BR-PRO-02 | Promoters are verified by the platform before they can promote. | Must | FR |
| BR-PRO-03 | Promoters can promote the products they have invested in, using the Promote button. | Must | FR |
| BR-PRO-04 | A product shows its promoters under "Promoted by". A product can have several promoters. | Must | FR |
| BR-PRO-05 | Sellers can choose to give promoters Electrons or a profit share. This is optional for the seller. | Must | FR |

## 6.12 Sellers and companies (SEL)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-SEL-01 | Sellers register with a company name or personal name and provide valid documents. | Must | FR |
| BR-SEL-02 | Sellers can list products with all the information required for a listing (see BR-CAT-04). | Must | FR |
| BR-SEL-03 | Each company has an "About the company" section with a short description and links to its website, LinkedIn, YouTube and others. | Must | FR |
| BR-SEL-04 | A company automatically gets a **verified tag** once the total sales of all its products pass **₹4,00,000 in a year**. | Must | FR |
| BR-SEL-05 | Sellers receive feedback on their products from experts (creators) and customers. | Should | PS |
| BR-SEL-06 | Siliconics keeps a **commission** on each sale; the rest is the seller's. | Must | CD |
| BR-SEL-07 | Sellers are paid **weekly** for orders whose 7-day return window has closed, minus the commission. | Must | CD |

## 6.13 Discovery and recommendations (DIS)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-DIS-01 | Siliconics shows **Products of the week**: the best products, chosen from sales and reviews. | Should | PS |
| BR-DIS-02 | Buyers see recommended products based on their previous purchases. | Should | PS |
| BR-DIS-03 | The home page shows recommended products (see BR-ACC-01). | Must | FR |

## 6.14 Notifications (NOT)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-NOT-01 | Users receive updates about orders, returns, launches, membership, Electrons and approvals by **email, SMS, WhatsApp and inside the website**. | Must | CD |
| BR-NOT-02 | Promotional messages (offers, launch alerts) are sent only to users who agreed to receive them, and users can change their choices at any time. | Must | Assumed |

## 6.15 Administration, trust and compliance (ADM)

| **ID** | **Requirement** | **Priority** | **Source** |
|:---|:---|:--:|:--:|
| BR-ADM-01 | The Siliconics team approves creators, verifies promoters and checks sellers' documents. | Must | FR |
| BR-ADM-02 | A clear legal compliance and rules document is prepared so that creators, promoters and sellers fully understand how the platform works. | Must | FR |
| BR-ADM-03 | An admin-only health monitor continuously checks that every part of the live platform works, including sign-ups, logins and a test purchase, and shows live activity. | Must | NFR |
| BR-ADM-04 | Health checks must not disturb real customers or affect stock, sales figures, rewards or verified tags. | Must | NFR |
| BR-ADM-05 | Personal data is protected. People can see and do only what their role allows, and the risk of personal data leaks is treated as a top priority. | Must | NFR |

# 7. Service quality expectations

These are the qualities customers and the client should experience. The exact technical targets (speeds, capacity, uptime figures) are kept in the Non Functional Requirements document, so they can be tuned without changing this document.

| **Quality** | **What users should experience** | **ID** |
|:---|:---|:---|
| Premium experience | The store feels smooth and premium to use. | BR-QUA-01 |
| Fast | No noticeable delays. Pages load quickly for every kind of user. | BR-QUA-02 |
| Always available | The store is available nearly all the time. | BR-QUA-03 |
| Handles launch rushes | The store stays up and responsive when huge numbers of people arrive at once, such as during a product launch. | BR-QUA-04 |
| Secure and private | Accounts, payments and personal data are protected. | BR-QUA-05 |
| Accessible | Colour-blind friendly, so no information depends on colour alone. | BR-QUA-06 |
| Watched over | Problems are spotted early by the health monitor (BR-ADM-03). | BR-QUA-07 |

# 8. Business rules at a glance

| **Rule** | **Value** |
|:---|:---|
| Signing up | Mobile number + OTP (main option) or Google account |
| Accounts | One role per account; at most 3 admin accounts |
| Electra Membership fee | ₹650 per year (can be paid with Electrons); renews automatically unless turned off |
| Value of an Electron | 1 Electron = ₹1 |
| Electrons for non-members | 0.5% on purchases of ₹2,500 or more, rounded up |
| Electrons for Electra Members | 2% on purchases of ₹800 or more |
| When Electrons can be used | After the 7-day return window closes; they expire 12 months later |
| Minimum Electrons to spend | None. Can pay part or all of an order |
| Member launch deal | 80% off, members only, first come first served; as many units as keep Siliconics' profit at 4% or more; the rest at normal price |
| Launch deal limit per member | Set by the seller for each launch |
| Returns | Return or replace within 7 days of delivery |
| Cash on delivery | Electra Members only, orders below ₹8,000 |
| Payment methods | UPI, credit card, net banking, Electrons |
| EMI | Not offered |
| Verified company tag | Automatic once yearly sales pass ₹4,00,000 |
| Commission | Kept by Siliconics on each sale (percentage per category to be agreed) |
| Seller payments | Weekly, for orders past the 7-day return window |
| Creator criteria | At least 5,000 followers on one platform, plus team approval |
| Creator reward share | From each product's reward pool; earlier reviews get a bigger share |
| Creator cash-out | 1 Electron = ₹1, minimum ₹250, paid weekly |
| Promoter rewards | Optional, decided by the seller: Electrons or profit share |

# 9. Key user journeys

These short stories show how the requirements fit together from each user's point of view.

### Journey 1: A visitor becomes a buyer

1.  Priya opens Siliconics and sees featured popular and local products and recommendations.

2.  She opens a smartwatch, reads creator reviews and buyer photos, and sees she would earn Electrons.

3.  She adds it to her cart without signing in.

4.  At checkout she signs in, pays by UPI and later tracks the order until it arrives.

5.  After delivery she rates the watch, adds a photo and gives a thumbs up to the creator review that helped her.

### Journey 2: A member grabs a launch deal

1.  Arjun pays ₹650 for Electra Membership. It will renew automatically next year unless he turns that off.

2.  A startup launches new earbuds exclusively on Siliconics. Arjun sees "Buy with 80% discount".

3.  He buys before the deal units run out (within the limit the seller set), uses some Electrons and earns 2% back, which he can use once the return window closes.

4.  Members who arrive after the deal units are gone see "All items on discount were purchased". The rest of the launch stock, and later the seller's own stock, sells at the normal price.

### Journey 3: A creator joins and reviews

1.  A tech YouTuber reads the "For Content Creators" page and signs up as a creator.

2.  They accept the terms, and the Siliconics team checks and approves them.

3.  They request a product demo, unbox it and post a review and rating.

4.  Buyers agree with the review, and the creator earns Electrons from the product's reward pool. Because they reviewed early, they get a bigger share.

5.  Once they have at least 250 Electrons, they cash them out and receive the money in their bank account in the weekly payout.

### Journey 4: A promoter backs a product

1.  An investor in a startup signs up as a promoter and is verified.

2.  They press Promote on the startup's product and appear under "Promoted by".

3.  The seller chooses to reward the promoter with Electrons or a profit share.

### Journey 5: A seller joins and grows

1.  A startup registers as a seller with its company documents.

2.  It lists products with full details, warranty terms and an About the company section.

3.  It receives reviews and feedback from creators and buyers, and is paid weekly for its sales, minus Siliconics' commission.

4.  Once its yearly sales pass ₹4,00,000, it automatically gets the verified tag.

### Journey 6: A buyer raises an issue

1.  A buyer's product arrives faulty. They open the order and raise an issue in a few quick steps.

2.  They follow the issue's status until it is resolved, under the product's warranty and replacement conditions.

# 10. Assumptions

These are not stated in the source documents but are assumed. The client should confirm or correct them.

- Siliconics operates in India, and all prices are in Indian rupees.

- Siliconics is a marketplace with many sellers, not a single shop.

- A cart started before signing in carries over after signing in (BR-ACC-06).

- Launch deals never sell more discounted units than were set aside (BR-LAU-06).

# 11. Dependencies

|  |
|----|
| **The first version is a prototype that runs only on free services (CD, 24 November 2026).** Paid services such as payments, delivery, SMS, WhatsApp, bank payouts, identity checks and production hosting are connected when the business goes live. Until then the prototype uses realistic test versions of them, and sign-in codes are shown to testers in a test inbox instead of being sent by SMS. Everything else works as it will in production. |

- A payment partner that supports UPI, credit cards and net banking, and handles payments securely. Not chosen yet; until it is, the first version works with a realistic test version.

- A delivery partner for shipping orders, including cash on delivery. Not chosen yet; until it is, the first version works with a realistic test version.

- The legal compliance and rules document for creators, promoters and sellers (BR-ADM-02), which needs legal review.

- Sellers willing to launch local products exclusively with a member discount.

# 12. Client decisions and open questions

The questions left open in version 1.0 were answered by the client on 23 November 2026. The answers are now part of the requirements above.

## 12.1 Decisions made

| **\#** | **Question** | **Decision** |
|:---|:---|:---|
| 1 | Is the launch discount exactly 80%? | Yes, 80%. |
| 2 | Limit on launch-deal units per member? | Set by the seller for each launch. |
| 3 | Who pays for the launch discount? | Siliconics buys the launch stock from the seller at a discount and sells enough at full price to keep at least 4% profit. |
| 4 | How does Siliconics earn money? | Commission on each sale (plus membership fees and launch stock profit). |
| 5 | Minimum criteria for creators? | At least 5,000 followers on one platform, active in the last 3 months, tech content; team decides. |
| 6 | How are creator rewards shared? | From a reward pool per product, by buyer agrees, with earlier reviews getting more. Creators can cash out (min ₹250, weekly). |
| 8 | When are Electrons credited? | Pending at purchase; usable after the 7-day return window. |
| 9 | Are Electrons removed on returns? Do they expire? | Yes, removed on cancel or return. They expire 12 months after becoming usable. |
| 12 | Can one person hold more than one role? | No. One role per account; another role needs a separate account. Up to 3 admins can switch views. |
| 15 | Returns policy and delivery? | 7-day return or replacement. Delivery partner to be chosen later. |
| 16 | Does membership renew automatically? | Yes, unless the member turns it off. |
| 17 | Website or apps? | Website for all devices; apps possibly later. |
| — | How do people sign up? | Mobile number + OTP (main option) or Google account. |
| — | How are sellers paid? | Weekly, after the return window, minus commission. |
| — | Which notification channels? | Email, SMS, WhatsApp and in-website notifications. |

## 12.2 Still open

| **\#** | **Question** | **Affects** | **Decision** |
|:---|:---|:---|:---|
| 7 | What proof does a promoter give to show they have invested in a startup? | BR-PRO-02 |  |
| 10 | Are member Electrons rounded up like non-member Electrons? | BR-REW-04 |  |
| 11 | Are Electrons earned on launch-deal purchases, and on the part of an order paid with Electrons? | BR-REW |  |
| 13 | Are debit cards and digital wallets accepted? | BR-PAY-01 |  |
| 14 | Is the ₹4,00,000 yearly sales threshold per calendar year or any 12 months? Can a company lose the verified tag? | BR-SEL-04 |  |
| 18 | What can sellers and admins see and do day to day (for example, sales and order screens)? | BR-SEL, BR-ADM |  |
| 19 | What commission percentage applies to each product category? | BR-SEL-06 |  |
| 20 | Who funds the creator reward pool, and how large is it? | BR-CRE-08 |  |
| 21 | Can promoters also convert Electrons into money? | BR-PRO-05 |  |
| 22 | Is the launch-deal 4% profit worked out on prices including or excluding GST? | BR-LAU-09 |  |
| 23 | Who keeps returned launch-stock units: Siliconics or the seller? | BR-LAU |  |

# 13. Change history

| **Version** | **Date** | **Changes** | **Approved by** |
|:---|:---|:---|:---|
| 1.0 (Draft) | 23 Nov 2026 | First version, written from the Problem Statement, Functional Requirements Checklist and Non Functional Requirements. |  |
| 1.1 (Draft) | 23 Nov 2026 | Client decisions added: one role per account, sign-up options, admin limit, revenue model, launch stock rule, deal limit, Electrons timing and expiry, returns, membership auto-renewal, creator criteria, reward pool and cash-out, seller payments, notifications. Open questions updated. |  |
| 1.2 (Draft) | 24 Nov 2026 | Dependencies: the first version is a free-services prototype; paid services are connected at go-live. |  |

# 14. Sign-off

By signing, the client and project manager agree that this document correctly describes the business requirements for Siliconics.

| **Name** | **Role**        | **Signature** | **Date** |
|:---------|:----------------|:--------------|:---------|
|          | Client          |               |          |
|          | Project manager |               |          |

# Appendix: Source documents

| **Document** | **What it contains** |
|:---|:---|
| Problem Statement | The business idea and problem, as first discussed with the client. |
| Functional Requirements Checklist | The detailed feature list agreed in later discussions with the client. |
| Non Functional Requirements | Technical quality targets: speed, capacity, uptime, security, monitoring. |

*Copies of these documents are kept in the project's docs/source folder.*
