## Step 3: Embedding in Qualtrics

### 🧩 Embedding the Chatbot in Qualtrics

You can embed the chatbot in a Qualtrics survey using an iframe. Qualtrics will display the chatbot interface directly inside a survey question.

To connect survey metadata such as participant ID and response ID to your chat logs, Qualtrics passes values into the chatbot through URL query parameters.

---

## Step 3.1: Create the Qualtrics Fields (`participant_id` and `response_id`)

Qualtrics needs values to send into the chatbot. The simplest method is to use Embedded Data.

1. Open your survey in Qualtrics.
2. Go to **Survey Flow**.
3. Click **Add a New Element Here** → choose **Embedded Data**.
4. Add the following fields (exact names recommended):
   - `participant_id`
   - `response_id`
5. Set the values:
   - If using recruitment software, set `participant_id` using piped text from that source.
   - Set `response_id` to Qualtrics’ built-in Response ID:
     ```
     response_id = ${e://Field/ResponseID}
     ```
6. Click **Apply Flow**.

Notes:
- If you do not have a participant ID source, the chatbot can still run using only `response_id`.
- The parameter names must match what the backend expects.

## Step 3.2: Put the Stimuli Text in a Question

The chatbot can receive contextual information through a `stimuli` URL parameter.

1. Add a question that contains the stimuli content.
   - Many users choose a **Descriptive Text** question.
2. Place this stimuli question **before** the chatbot question so participants see it first.

Qualtrics assigns this question an internal ID such as `QID116`. You will use this ID in the iframe code.

## Step 3.3: Find the Stimuli Question ID (QID)

You need the Qualtrics Question ID for the stimuli question.

Common ways to find it:
- Click the stimuli question and check the question settings.
- Look at the browser URL while editing the question.
- Inspect the preview page source and search for `QID###`.

Once identified, replace `QID116` in the iframe example with your actual question ID.

## Step 3.4: Get Your Public Application URL

Your iframe must point to the public URL of your running AWS deployment.

If using Cloudflare Tunnel:

1. Start your EC2 instance.
2. Start the Flask server.
3. Start the Cloudflare tunnel:
   ```bash
   cloudflared tunnel --url http://localhost:5000```

4. Copy the generated URL, which will look like:

```https://random-name.trycloudflare.com ```

Important:
The iframe must point to the public tunnel URL.
Do not link directly to local files such as ```server.py``` or ```index.html```.

## Step 3.5: Add the iframe Question in Qualtrics

1. Add a Descriptive Text question where the chatbot should appear.
2. Open the Rich Content Editor.
3. Switch to HTML View using the <> button.
4. Paste the iframe code below.

```html
<iframe
  src="https://your-tunnel-url.trycloudflare.com?participant_id=${e://Field/participant_id}&response_id=${e://Field/ResponseID}&stimuli=${q://QID116/ChoiceGroup/SelectedChoices}"
  width="100%"
  height="700"
  style="border:1px solid #ccc; border-radius:8px;">
</iframe>
```
## Step 3.6: Final Configuration Checklist
* Replace your-tunnel-url.trycloudflare.com with your actual Cloudflare URL.
* Replace QID116 with the correct Qualtrics Question ID.
* Confirm that participant_id and response_id are defined in Survey Flow.
* Ensure the EC2 instance and Cloudflare tunnel are running before launching the survey.
