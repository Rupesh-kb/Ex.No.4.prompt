# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 7/12/26                                                                          
### REGISTER NUMBER : 212224060223
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 


### Use Case: AI-Powered Retail and E-Commerce Shopping Assistant

### Problem Statement:
Customers often face difficulties when shopping online because of the large number of products, confusing product descriptions, different prices, and difficulty in identifying products that match their needs and budget.

Traditional online shopping platforms provide product filters and search options, but they may not fully understand customer preferences or provide personalized guidance.

Therefore, an AI-powered Retail and E-Commerce Shopping Assistant is proposed to understand customer requirements through natural language prompts, recommend suitable products, compare product features, and provide personalized shopping suggestions. By using different prompt engineering techniques, the system can improve the shopping experience, save customers' time, and support better purchasing decisions.

### Objectives:
1. Understand customer requirements through natural language.
2. Recommend suitable products based on budget and preferences.
3. Compare products based on price, features, and quality.
4. Provide personalized shopping suggestions.
5. Answer customer questions about products.
6. Improve the overall online shopping experience.

---
## Prompting Techniques:
### 1. Zero-Shot Prompting

**Prompt:**
```text
Act as an AI shopping assistant.

Recommend five important features that a customer
should consider before buying a smartphone under
₹25,000.

Explain each feature in simple language.
```

**ChatGPT Response:**

Before buying a smartphone under ₹25,000, customers should consider these five features:

1. **Processor:** A good processor helps the phone run applications smoothly.
2. **RAM:** At least 8GB RAM is useful for multitasking.
3. **Camera:** Choose a phone with good camera quality for clear photos.
4. **Battery:** A 5000mAh battery is suitable for long usage.
5. **Storage:** At least 128GB storage is recommended for apps, photos, and videos.

**Claude Response:**

Five features to check before buying a smartphone under ₹25,000:

1. **Processor:** The phone's brain. A recent mid-range chip keeps apps and games running smoothly.
2. **RAM and Storage:** 6-8GB RAM lets you keep many apps open, and 128GB storage is a sensible minimum.
3. **Display:** AMOLED gives better colours, and a 90Hz or 120Hz refresh rate makes scrolling smoother.
4. **Camera:** Sensor quality and photo processing matter more than megapixels. Check real photo samples.
5. **Battery and Charging:** 5000mAh lasts a full day, and 33W or faster charging saves time.

---

### 2. Few-Shot Prompting

**Prompt:**
```text
Act as an AI shopping assistant.

Follow these examples to recommend products.

Example 1:
Customer: I need a budget laptop for online classes.
Recommendation: Choose a laptop with 8GB RAM,
SSD storage, and good battery life.

Example 2:
Customer: I need headphones for music.
Recommendation: Choose headphones with good sound
quality, comfortable ear cushions, and long battery life.

Now answer this customer:

Customer: I need a smartphone for gaming under ₹20,000.

Provide a recommendation in the same format and
simple language.
```

**ChatGPT Response:**

**Customer:** I need a smartphone for gaming under ₹20,000.

**Recommendation:** Choose a smartphone with:

- A powerful processor for smooth gaming.
- At least 8GB RAM for better performance.
- A 5000mAh battery for longer gaming sessions.
- A good cooling system to reduce heating.
- A high refresh rate display for smooth visuals.

**Claude Response:**

Customer: I need a smartphone for gaming under ₹20,000.

Recommendation: Choose a smartphone with a fast gaming processor, 6-8GB RAM, a 90Hz or higher display, a 5000mAh battery with fast charging, and good heat control.

---

### 3. Chain-of-Thought Prompting

**Prompt:**
```text
Act as an online shopping advisor.

A customer wants to buy a laptop.

Laptop A:
Price: ₹45,000
RAM: 8GB
Storage: 512GB SSD
Battery: 6 hours

Laptop B:
Price: ₹52,000
RAM: 16GB
Storage: 512GB SSD
Battery: 8 hours

Compare both laptops based on price, RAM, storage,
and battery life.

Explain the comparison step by step and suggest
which laptop is better for a college student.
Use simple language.
```

**ChatGPT Response:**

**Step 1: Compare the price**

Laptop A costs ₹45,000, while Laptop B costs ₹52,000. Laptop A is cheaper.

**Step 2: Compare RAM**

Laptop A has 8GB RAM. Laptop B has 16GB RAM. Laptop B is better for multitasking.

**Step 3: Compare storage**

Both laptops have 512GB SSD storage. So, both are equal in this feature.

**Step 4: Compare battery**

Laptop A provides 6 hours of battery life, while Laptop B provides 8 hours.

**Step 5: Final Recommendation**

Laptop A is suitable for students with a limited budget. Laptop B is better for programming, multitasking, and longer battery usage.

**My suggestion:** Laptop B is a better overall choice if the customer can afford the additional ₹7,000.

**Claude Response:**

**Step 1 - Price:** Laptop B costs ₹7,000 more (about 15% extra).

**Step 2 - RAM:** B has double the RAM (16GB vs 8GB). 8GB works today but may feel tight in 2-3 years.

**Step 3 - Storage:** Both have 512GB SSD, so they are equal.

**Step 4 - Battery:** B lasts 2 hours longer (8 vs 6 hours), which helps on a busy college day.

**Step 5 - Decision:** Laptop B is the better choice for a college student because it is more future-proof and lasts longer on battery. Choose Laptop A only if the budget is strict and use is mostly notes, browsing, and online classes.

---

### 4. Persona Pattern

**Prompt:**
```text
You are an experienced online shopping consultant.

A customer wants to buy a washing machine for a
family of four.

Suggest the important features they should look for.
Also recommend whether a front-load or top-load
washing machine is suitable.

Explain the advantages of both types in simple language.
```

**ChatGPT Response:**

For a family of four, a washing machine with a capacity of 7–8 kg is a good choice.

**Front-Load Washing Machine:**
- Uses less water.
- Provides better washing performance.
- Usually consumes less energy.
- Generally costs more.

**Top-Load Washing Machine:**
- Usually costs less.
- Easy to load clothes.
- Convenient for daily use.
- May consume more water.

**My Recommendation:**

A 7–8 kg washing machine is suitable for a family of four. Choose a front-load model if water and energy savings are important. Choose a top-load model if you prefer convenience and a lower initial cost.

**Claude Response:**

**Important features:**
- Capacity: 7-8 kg.
- Inverter motor (quieter and more efficient).
- Good energy rating.
- Useful wash programs (quick, heavy, delicate).
- Nearby service centre and a good motor warranty.

**Front-load advantages:** Saves water and power, cleans well, is gentler on clothes, and spins faster.

**Top-load advantages:** Cheaper, easy to load, shorter cycles, allows adding clothes mid-wash, and copes better with uneven water supply.

**Recommendation:** Choose a 7-8 kg front-load if you want long-term savings. Choose a top-load if your budget is tight or your water supply is not steady.

---

### 5. Reverse Prompting

**Prompt:**
```text
I want to build an AI shopping assistant that
recommends suitable products to customers.

Before generating product recommendations,
identify what information is needed from customers.

List the important details required, such as budget,
product category, brand preference, and features.

Then create a reusable prompt template for
generating personalized product recommendations.

Finally, demonstrate it using a fictional customer.
```

**ChatGPT Response:**

**Step 1: Required Customer Information**

The AI needs the following details:

1. Product category.
2. Customer budget.
3. Preferred brand.
4. Required features.
5. Purpose of buying the product.

**Step 2: Reusable Prompt Template**

```text
Act as an AI shopping assistant.

Product Category: [Enter product]
Budget: [Enter budget]
Brand Preference: [Enter brand]
Required Features: [Enter features]
Purpose: [Enter purpose]

Recommend three suitable products.
Explain their main features and advantages.
Suggest the best option based on customer needs.
Use simple language.
```

**Step 3: Example Response**

Customer details:

- Product: Smartphone
- Budget: ₹25,000
- Brand: Any brand
- Features: Good camera, 5G, 8GB RAM
- Purpose: Photography and daily use

**Recommendation:**

The customer should look for a smartphone with 8GB RAM, 5G connectivity, a good camera, and a battery of around 5000mAh.

The AI should compare available models and suggest the one that best matches the customer's requirements.

**Claude Response:**

**Step 1: Information needed**

1. Product category.
2. Budget range.
3. Main purpose.
4. Must-have features.
5. Brand preference.
6. Constraints (size, weight, OS, delivery).

**Step 2: Reusable Template**

```text
Act as an AI shopping assistant.

Category: [category]
Budget: ₹[min] to ₹[max]
Purpose: [how it will be used]
Must-Have Features: [list]
Brand Preference: [brand or "any"]
Constraints: [size, weight, OS, etc.]

If any detail is missing, ask up to 3 short questions first.
Recommend 3 products with price, 3 strengths, and 1 drawback each.
Name the best pick and explain why. Use simple language and do
not invent specifications.
```

**Step 3: Fictional Customer (Priya, travel photographer)**

- Category: Smartphone
- Budget: ₹20,000-₹25,000
- Purpose: Travel photography
- Must-have: 5G, 8GB RAM, good camera
- Constraint: Not too heavy

**Output:**

Three options (camera-focused, balanced, performance-focused).

**Best pick:** The camera-focused phone, because Priya's main goal is photography and it still meets her 5G and 8GB RAM needs.

---

### 6. Graph Prompting

**Prompt:**
```text
Act as an AI shopping assistant.

Create a simple knowledge graph for an online
shopping recommendation system.

Connect the following concepts:
1. Customer
2. Budget
3. Product Category
4. Product Features
5. Brand
6. Product Recommendation

Explain how these concepts are connected.

Also give one example of a smartphone recommendation
based on customer requirements.
```

**ChatGPT Response:**

**Step 1: Knowledge Graph**

```text
                  CUSTOMER
                      |
          -------------------------
          |           |           |
        BUDGET     CATEGORY    FEATURES
          |           |           |
       ₹25,000    SMARTPHONE   CAMERA, 5G,
                                RAM
                      |
                    BRAND
                      |
                      |
             PRODUCT RECOMMENDATION
```

**Step 2: Example**

Customer requirements:

- Budget: ₹25,000
- Category: Smartphone
- RAM: 8GB
- Connectivity: 5G
- Camera: Good quality

**Recommendation:**

The AI suggests smartphones that match these requirements and compares their prices and features.

The customer can then choose the most suitable product.

**Claude Response:**

**Knowledge Graph:**

```text
CUSTOMER --sets--------> BUDGET ----------------+
   |                                            |
   +--chooses----------> CATEGORY ---+          |
   |                                |          v
   +--wants------------> FEATURES --+--> PRODUCT
   |                                |    RECOMMENDATION
   +--may prefer-------> BRAND -----+          |
                                              |
                                              v
                                        shown to CUSTOMER
```

**How they connect:**

- Customer sets a Budget, chooses a Category, wants Features, and may prefer a Brand.
- Budget filters out products that cost too much.
- Category decides which Features matter (phones: camera, battery).
- Brand offers products with different Features.
- All of these combine to create the Product Recommendation.

**Example:**

Budget ₹25,000 + Smartphone + 8GB RAM + 5G + good camera.

The system removes phones above budget, keeps only 5G phones with 8GB RAM, ranks them by camera quality, and recommends the top match.

---

### 7. Active Prompting

**Prompt:**
```text
Act as an interactive AI shopping assistant.

A customer wants to purchase a laptop.

Before recommending products, ask five questions
to understand their requirements.

Ask about:
1. Budget
2. Purpose of use
3. Preferred brand
4. Required RAM and storage
5. Battery life preference

After receiving the answers, suggest a suitable
laptop configuration and explain why it is suitable.

Do not provide the final recommendation until
the customer answers the questions.
```

**ChatGPT Response:**

Before recommending a laptop, I would ask the customer these five questions:

**Question 1:** What is your budget?

Example: ₹30,000–₹50,000.

**Question 2:** What is the main purpose of buying the laptop?

Example: Gaming, programming, office work, or online classes.

**Question 3:** Do you prefer any particular brand?

Example: HP, Dell, Lenovo, Asus, or Acer.

**Question 4:** How much RAM and storage do you need?

Example: 8GB or 16GB RAM and 512GB SSD.

**Question 5:** How important is battery life?

Example: 4–5 hours or 8–10 hours.

**Next Step:** After receiving these answers, the AI will suggest laptops that match the customer's needs and budget.

**Claude Response:**

Happy to help you find a laptop! Please answer these five questions:

1. What is your budget? (e.g., ₹40,000-₹55,000)
2. What will you mainly use it for? (college, programming, editing, gaming, office work)
3. Do you prefer a brand? (HP, Dell, Lenovo, Asus, Acer, or none)
4. How much RAM and storage do you need? (e.g., 8GB/16GB RAM, 512GB/1TB SSD)
5. How important is battery life? (a few hours is fine, or 8-10 hours for all-day use)

Once you reply, I will suggest a suitable laptop configuration and explain why it fits.

---

### Summary of the Seven Techniques

| Prompt Type | Main Purpose | Retail Application |
|---|---|---|
| Zero-Shot | Direct instructions | Suggest smartphone features |
| Few-Shot | Learn from examples | Gaming phone recommendation |
| Chain-of-Thought | Step-by-step comparison | Compare two laptops |
| Persona Pattern | Assign a role | Shopping consultant |
| Reverse Prompting | Identify required information | Personalized recommendations |
| Graph Prompting | Connect related information | Product recommendation system |
| Active Prompting | Ask questions first | Understand customer needs |

---
### Comparison:

| Prompting Technique | ChatGPT Response – Analysis | Claude Response – Analysis | Better Response |
|---|---|---|---|
| **1. Zero-Shot** | Clearly explains five important smartphone features. Uses simple language and gives practical suggestions. | Covers the same features but adds display refresh rate, charging speed, and camera sensor quality. | **Claude** – More detailed and informative. |
| **2. Few-Shot** | Follows the given examples and provides five useful gaming smartphone requirements. | Follows the requested format and gives a concise recommendation with important gaming features. | **ChatGPT** – More structured and easier to understand. |
| **3. Chain-of-Thought** | Compares price, RAM, storage, and battery step by step. Gives a clear final recommendation. | Includes the same comparison and adds the percentage price difference and future-proofing explanation. | **Claude** – Provides deeper comparison and reasoning. |
| **4. Persona Pattern** | Explains front-load and top-load washing machines with simple advantages and a clear recommendation. | Includes additional features such as inverter motor, energy rating, wash programs, and service support. | **Claude** – Gives more complete buying guidance. |
| **5. Reverse Prompting** | Identifies customer requirements and creates a reusable prompt template with an example. | Adds constraints, follow-up questions, three product options, strengths, drawbacks, and a fictional customer. | **Claude** – More practical and detailed template. |
| **6. Graph Prompting** | Provides a simple knowledge graph and explains the relationship between customer requirements and recommendations. | Shows relationships using labelled connections and explains how the system filters and ranks products. | **Claude** – Better representation of relationships. |
| **7. Active Prompting** | Asks five relevant questions with examples to understand customer needs. | Asks the same five questions in a more conversational and compact format. | **ChatGPT** – More explanatory questions with examples. |

###  Conclusion

The seven prompt engineering techniques demonstrate how AI can improve retail and e-commerce shopping experiences.

Zero-shot and few-shot prompting help generate product suggestions, while chain-of-thought prompting helps compare products. Persona prompting provides expert-like guidance, reverse prompting identifies customer requirements, graph prompting connects product information, and active prompting collects customer preferences before making recommendations.

These techniques help customers find suitable products, compare features, save time, and make better purchasing decisions.





# Result: The various types of Prompts are executed successfully with generated the report.
