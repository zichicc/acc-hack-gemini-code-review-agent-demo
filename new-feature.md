# New Feature: API Key Authentication

## 1. Feature Overview

This feature enhances the application's security by requiring API key authentication for **all** endpoints. Any client wishing to interact with the API must provide a valid, secret API key.

- **Header:** `X-API-KEY`
- **Error Code for Failure:** `401 Unauthorized`

This provides a necessary layer of security to prevent unauthorized access to the application and its data.

## 2. Test Cases and Verification

The following test cases were executed to verify the correct implementation of the security feature.

| Command                                                                                                                              | Expected Outcome   |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| `curl -i http://localhost:8080/`                                                                                                     | `401 Unauthorized` |
| `curl -i http://localhost:8080/api/users`                                                                                            | `401 Unauthorized` |
| `curl -i -H "X-API-KEY: wrongkey" http://localhost:8080/api/users`                                                                     | `401 Unauthorized` |
| `f    `                                                                    | `200 OK`           |
| `curl -i -X POST -H "Content-Type: application/json" -H "X-API-KEY: secretkey" -d '{"name": "Jane", "email": "jane@example.com"}' http://localhost:8080/api/users` | `201 Created`      |

## 3. Local Deployment

To build and run the application locally, ensure you have Docker and Docker Compose installed.

1.  **Build and Run:**
    ```bash
    docker compose up
    ```
    The application will be available at `http://localhost:8080`.

2.  **Interacting with the API:**
    When using `curl` or any other client, you must include the API key in the `X-API-KEY` header. The default key for local development is `secretkey`.
    ```bash
    curl -H "X-API-KEY: secretkey" http://localhost:8080/api/users
    ```

## 4. Deployment to Google Cloud Run

Follow these steps to deploy the containerized application to Google Cloud Run.

### Prerequisites
- Google Cloud SDK (`gcloud`) is installed and configured.
- Docker is installed.
- You have a Google Cloud project with the Artifact Registry and Cloud Run APIs enabled.

### Steps

1.  **Set Environment Variables:**
    ```bash
    export PROJECT_ID="your-gcp-project-id"
    export REGION="your-gcp-region" # e.g., us-central1
    export IMAGE_NAME="fastapi-secure-app"
gcloud config set project $PROJECT_ID
    ```

2.  **Build the Docker Image:**
    ```bash
    docker build -t $IMAGE_NAME .
    ```

3.  **Configure Docker to push to Artifact Registry:**
    ```bash
    gcloud auth configure-docker $REGION-docker.pkg.dev
    ```

4.  **Tag and Push the Image:**
    ```bash
    docker tag $IMAGE_NAME $REGION-docker.pkg.dev/$PROJECT_ID/containers/$IMAGE_NAME
    docker push $REGION-docker.pkg.dev/$PROJECT_ID/containers/$IMAGE_NAME
    ```

5.  **Create the API Key Secret in Secret Manager:**
    This is the best practice for handling secrets. Do not pass the key directly as an environment variable.
    ```bash
    echo -n "your-production-secret-key" | gcloud secrets create api-key --data-file=-
    ```

6.  **Deploy to Cloud Run:**
    This command deploys the application and securely mounts the API key from Secret Manager.
    ```bash
    gcloud run deploy $IMAGE_NAME \
      --image $REGION-docker.pkg.dev/$PROJECT_ID/containers/$IMAGE_NAME \
      --region $REGION \
      --allow-unauthenticated \
      --set-secrets=API_KEY=api-key:latest
    ```
    After deployment, Cloud Run will provide a URL for your new service.
