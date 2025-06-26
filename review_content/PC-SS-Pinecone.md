## 1. Overview

The following document contains guidelines to help you maximize the time spent during this self-study session. 

---

## 2. Topics

Following are the list of topics that can be studied during this time. Use your own discretion and comfort-level to determine which topics to spend the most amount of time on. 

* Pinecone
* API and Key Permissions
* Console vs SDK
* Vector DB Algorithms
* Distance Metric Selection
* Serverless vs Pod-based Index
* Namespace
* Data Processing for Upsert
* Vector CRUD Operations
* Metadata
* Querying the Index and Namespace
* Metadata Filtering
* Backups and Collections
* Performance Operations



---

## 3. Questions

Here are some questions to help with studying. Try answering them on your own and spend time on those that may stump you. 

1. What is Pinecone and what problem does it solve?
2. How does Pinecone differ from traditional relational or document databases?
3. What types of applications typically benefit from using Pinecone?
4. What is an API key used for in Pinecone?
5. How do you securely manage API keys in a production application?
6. Can Pinecone API keys be scoped for specific permissions?
7. What are the primary use cases for using the Pinecone Console?
8. When would you choose to use the SDK over the Console?
9. What are the limitations of using the Console for vector operations?
10. What is an Approximate Nearest Neighbor (ANN) algorithm and why is it important?
11. Which vector search algorithm does Pinecone use under the hood?
12. What trade-offs exist between exact search and ANN search?
13. What are the three main distance metrics supported by Pinecone?
14. When should you use cosine similarity instead of dot product?
15. How does the choice of distance metric relate to your embedding model?
16. What is the main difference between a serverless index and a pod-based index in Pinecone?
17. Which deployment type is better suited for large-scale production workloads?
18. What are the benefits of using serverless indexes during prototyping?
19. What is a namespace in Pinecone?
20. How do namespaces help organize data within an index?
21. Can two vectors with the same ID exist in different namespaces?
22. What are the three required components when formatting a vector for upsert?
23. Why is it important to use the same embedding model for upserting and querying?
24. What can happen if your vectors have inconsistent dimensions?
25. How do you update an existing vector in Pinecone?
26. What method would you use to remove a vector from an index?
27. What is the difference between fetching a vector and querying the index?
28. What is metadata in the context of Pinecone vectors?
29. How can metadata be used during a query?
30. What are some best practices when designing metadata for large-scale use?
31. What does Pinecone return when you run a query?
32. How do you target a specific namespace during a query?
33. What factors determine the accuracy of the results returned by a query?
34. What kind of expressions can you use for metadata filtering?
35. How would you query for all vectors where `category` equals `"news"`?
36. What happens if you provide an invalid metadata filter expression?
37. What is a collection in Pinecone?
38. When is a collection automatically created?
39. How can you restore an index from a collection?
40. Why is batching important when upserting vectors?
41. How can you monitor performance and usage metrics in Pinecone?
42. What are some key strategies to reduce query latency in Pinecone?

---

## 4. Activity Ideas (Generic)

This section includes activity ideas to use for self studying. 

1. Flash Cards - Create either virtual or physical flash-cards, with questions/terms on one side and answers/definitions on the other. Optionally work on small groups so you can create more and also test each other. 
2. Review - Look through your curriculum and identify topics that you feel less comfortable with. Read up on any associated materials and do your own research to reinforce your knowledge in that area. 
3. Practical Application - If applicable, try to implement topics in a simple, practical application. Research online for ideas if needed. 