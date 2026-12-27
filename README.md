# Fashion-AI-CaseStudy

Objectives: 

The main objective of this project is to develop a fashion query response system that utilizes AI models to provide detailed and user-friendly responses to fashion-related queries. The system aims to enhance user experience by generating informative and contextually relevant answers, thereby assisting users in finding fashion items based on their preferences. 

Design: 

The project involves two main layers: the search layer and the generation layer. The search layer is responsible for retrieving relevant fashion items from the dataset based on keyword matching or predefined criteria. The generation layer utilizes AI models like Sentence Transformer to generate detailed responses to user queries, incorporating context and generating natural language responses. 

Implementation: 

The implementation involved several steps, including data preprocessing, model integration, and query response generation. 

Data Preprocessing: 

The CSV dataset was formatted to enhance data quality and readability. 
Blank entries were replaced, decimal points were standardized, and unnecessary columns were removed. 
Text columns were cleaned to remove HTML tags and extra characters. 

Model Integration: 

Advanced AI models like Sentence transformer were integrated into the system to generate responses to user queries. 
Queries were passed through the model to generate detailed and contextually relevant responses.

Query Response Generation: 

User queries were processed by both the search layer and the generation layer. 
The search layer retrieved relevant fashion items from the dataset. 
The generation layer utilized AI models to generate detailed responses to user queries, incorporating context and generating natural language responses.
