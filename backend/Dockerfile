#baseimg
FROM python:3.12-slim

#install system dependencies required by Whisper and clean up apt cache
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*

#working directory
WORKDIR /backend

#copy dir
COPY requirements.txt .

#install dependencies
RUN pip install --no-cache-dir -r requirements.txt

#copy app files
COPY . .

#expose port
EXPOSE 5000

#run the app
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--timeout", "3000", "backend_app:app"]