# mini-rag

This is a minimal implementation of the RAG Model for question and answering.

## Requirements

- Python 3.8 or later


#### Install Python using MiniConda

1) Download and install MiniConda from [here](https://www.anaconda.com/download/success?reg=skipped&path=distribution)

2) Create new environment using the following Command:
```bash 
$ conda create -n mini-rag-app python=3.14
```

3) Activate the environment
```bash
$ conda activate mini-rag
```

### (Optional) Setup your command line interface for better readability
```bash 
export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
```

## Installation

### Install the required packages

```bash
$ pip install -r requirements.txt
```
### Setup the environment variables

```bash
$ cp .env.example .env
```

Setup your environment variables in the `.env` file. For example, set the `OPENAI_API_KEY` value.

## Run FastAPI server

```bash
$ uvicorn main:app --reload --host 127.0.0.1 --port 8123
```

## Postman Collection

Download the postman collection from [/assets/Mini_rag_app.postman_collection.json](/assets/Mini_rag_app.postman_collection.json)
