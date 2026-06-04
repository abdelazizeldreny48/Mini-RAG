# Mini-RAG

This is a minimal implementation of the RAG model for question answering.

## Requirements

-Python 3.8 or later (version used = 3.11)

### Install Python using MiniConda

1) Download and install MiniConda from here : (https://www.anaconda.com/download/success?reg=skipped)
2) Create a new environment using the following command:
'''bash
$ conda create -n mini-rag-app python=3.11
'''
3) Activate the environment:
'''bash
$ conda activate mini-rag-app
'''

## Installation
### Install the required packages

'''bash
$ pip install -r requirements.txt
'''

### Setup the environment variables

'''bash
$ cp .env.example .env
'''

set your environment variables in the '.env' file. Like 'OPENAI_API_KEY' value.

## Run the fastAPI server
'''bash
$ uvicorn main:app --reload --host 0.0.0.0 port 5000
'''

## POSTMAN Collection

Download the POSTMAN collection from here [[assets/mini-rag-app.postman_collection.json](assets/mini-rag-app.postman_collection.json)]