# Simple Scalable Beam Data Processing Pipeline                                 
                                                                                
A production-ready Apache Beam pipeline for processing text data at scale,      
optimized for Cloud Dataflow. This repository provides a complete solution for  
generating sentence embeddings from CSV data and storing them in MongoDB and    
Qdrant vector databases.                                                        
                                                                                
## Why This Repository                                                          
                                                                                
This repository solves the common challenge of processing large text datasets   
efficiently. It provides:                                                       
- A scalable pipeline that can handle millions of text records                  
- Integration with modern vector databases (Qdrant) and document stores         
(MongoDB)                                                                       
- Optimized batch processing for cost-effective cloud execution                 
- State management for fault tolerance and resumability                         
                                                                                
## Background                                                                   
                                                                                
Many machine learning applications require processing text data into embeddings 
for similarity search, classification, or recommendation systems. This pipeline 
addresses the need for:                                                         
- Processing CSV data containing text fields                                    
- Generating embeddings using OpenAI APIs                                       
- Storing results in production-ready databases                                 
- Running efficiently on Google Cloud Dataflow                                  
                                                                                
## Use Cases                                                                    
                                                                                
This pipeline is ideal for:                                                     
- Product recommendation systems using text descriptions                        
- Document similarity search applications                                       
- Large-scale text classification preprocessing                                 
- Any application requiring vector embeddings from text data                    
                                                                                
## Quick Start                                                                  
                                                                                
```bash                                                                         
# Install dependencies                                                          
                                                                                
# Run locally with DirectRunner                                                 
                                                                                


Detailed Installation and Usage                                                 

Prerequisites                                                                   

 • Python 3.8+                                                                  
 • Google Cloud SDK installed and authenticated                                 
 • Google Cloud Storage bucket                                                  
 • MongoDB and Qdrant instances                                                 
 • OpenAI API key                                                               

Local Execution                                                                 

 1 Install dependencies: pip install -r requirements.txt                        
 2 Prepare your CSV input file (default expects columns compatible with the     
   schema)                                                                      
 3 Run the pipeline: python main.py -r DirectRunner                             

Cloud Dataflow Execution                                                        

 1 Set up a GCS bucket and upload your input CSV                                
 2 Configure your MongoDB and Qdrant instances                                  
 3 Run the pipeline:                                                            

                                                                                
    --project your-gcp-project \                                                
    --gcs-bucket your-bucket-name \                                             
    --runner DataflowRunner \                                                   
    --input-source gs://your-bucket/path/to/input.csv \                         
    --qdrant-api-url your-qdrant-url \                                          
    --qdrant-api-key your-qdrant-key \                                          
    --openai-api-key your-openai-key \                                          
    --mongo-uri your-mongo-uri                                                  
                                                                                


Development Progress                                                            

Current features:                                                               

 • Complete Beam pipeline implementation                                        
 • Batch processing with fault tolerance                                        
 • Integration with MongoDB and Qdrant                                          
 • State management for pipeline resumption                                     
 • Configurable through command-line arguments                                  


What This Repository Doesn't Yet Solve                                          

 • Real-time/streaming processing (currently batch-only)                        
 • Automatic schema inference from arbitrary CSV files                          
 • Multi-language text processing                                               
 • Advanced error handling for API failures                                     


Contributing                                                                    

Contributions are welcome! Please:                                              

 1 Fork the repository                                                          
 2 Create a feature branch                                                      
 3 Submit a pull request with tests                                             


License                                                                         

This project is licensed under the Apache License 2.0 - see the LICENSE file for
details.                                                                        

