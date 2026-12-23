## About RAG_retrieve_with_OpenAI
This project is to build how orchestration framework retriever function works behind the scene. it shows how to build 
sentence aware chunk function, embedding with OpenAI LLM, cosine similartity and retriever function

## How to run
This notebook can be run on VScode, Jupiter Notebook etc.
it require the following libraries
1. python
2. openAI
3. numpy etc

## Project snapshots

### Imported libraries
![imported libraries](snapshots/libraries.png)

### Kmowledge base
![knowledge base](snapshots/knowledge_base.png)

### sentence Aware function
![sentence Aware function](snapshots/sentence_aware_function.png)

### Embedding
![Embedding](snapshots/embedding.png)

### Expected result
![Expected result](snapshots/expected_results.png)

### Retriever function
![Retriever function](snapshots/retriever_function.png)

### customer questions
![customer function](snapshots/customer_questions.png)

### model performance
![model performance](snapshots/model performance.png)

## Model Result
|Questions| Expected Outcome| Is Expected Outcome in top 3 (position)|
|---|---|---|
|"How long will my package take to get to Kano?"|'Deliveries within Lagos arrive within 24 hours, while deliveries to other states take 3 to 5 working days.'| Yes (1st) |
|"My phone arrived with a broken screen. What should I do?"|Damaged or missing items must be reported within 48 hours of delivery, with photos of the package.'| Yes (1st) |
|"Can I send my gold necklace through you?"|"Cash, jewellery, live animals and flammable items are not accepted"| Yes (1st)|
|"I changed my mind about sending the parcel. Will I be charged?"|Customers may cancel an order for free before pickup, but a fee of NGN 1,000 applies once a rider has been assigned.'| Yes (1st) |
|"Do you deliver to Ghana?"|NaijaSwift delivers parcels to all 36 states and the Federal Capital Territory.| Yes (3rd) |

The policy doesn't really have definite answer for question number 5.
