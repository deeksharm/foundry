from openai import OpenAI

client = OpenAI(
    api_key=AZURE_OPENAI_API_KEY,
    base_url=f"{AZURE_OPENAI_ENDPOINT.rstrip('/')}/openai/v1/"
)


------------------------


pip install fastapi

pip install python-multipart

python -m pip install "fastapi[standard]"


python -m uvicorn main:app --reload
