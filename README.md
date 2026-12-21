# What I Learned in PBEL IBM Classes

This note summarizes three topics I learned in the PBEL IBM classes: IBM Watson Text to Speech, IBM Watson Speech to Text, and IBM Cloudant database operations using Postman.

| Topic | What I learned | Description and practical use |
|---|---|---|
| **Text to Speech (TTS)** | Convert written text into spoken audio with IBM Watson Text to Speech. | Send text to the Watson service using a `POST` request and choose an output audio format and voice. The service returns audio that can be saved and played. This is useful for voice-based apps, accessibility, and reading text aloud. |
| **Speech to Text (STT)** | Convert recorded speech into written text with IBM Watson Speech to Text. | Send an audio file to the Watson service using a `POST` request with the appropriate audio content type. The service analyzes the audio and returns a transcription. This is useful for captions, voice commands, and turning recordings into text. |
| **Cloudant and Postman** | Create a Cloudant service and database and documents, then use Postman to authenticate and work with the data. | After creating a database, request an IBM Cloud IAM access token in Postman and use it as a Bearer token for Cloudant requests. A `POST` request to the database can create a document; use the document ID returned in the response in a `GET` request to retrieve and view that document. |

## Cloudant and Postman: workflow

1. **Create a Cloudant database** in the Cloudant dashboard, or create one through the Cloudant API.
2. **Request an access token in Postman** from the IBM Cloud IAM token endpoint using the API-key grant flow. Keep the API key private; do not put it in a shared document or commit it to source control.
3. **Create a document** by sending a `POST` request to the Cloudant database endpoint with a JSON body. For example:

   ```json
   {
     "_id": "2df6d5ffg6sdf4"
     "title":"harshit",
     "department": "computer_science_and_engineering"
   }
   ```

4. **Save the document ID** returned by the successful `POST` response.
5. **Retrieve the document** with a `GET` request to the document endpoint, using that ID. The response displays the saved JSON document.

For both Cloudant requests, configure Postman to send the access token as a **Bearer Token** and set the request body content type to `application/json` when sending JSON. Use your own IBM Cloud service URL and database name; never include access tokens, API keys, or other credentials in this learning note.

## Key takeaway

These classes introduced me to cloud AI services for processing speech and to a document database workflow: authenticate, create a document with `POST`, and retrieve it with `GET`.
