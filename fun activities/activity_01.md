
## Activity: Image Generation Using an AI Model

### Objective
Generate an image from a text prompt using a pretrained AI model.

---

### Required Tools
- **Google Colab** – To access a free GPU  
- **Hugging Face** – To download a pretrained image generation model  

---

## Step 0: Create a Hugging Face Access Token

### Step 0.1: Sign in to Hugging Face
1. Open the Hugging Face website  
2. Sign in or create a new account  

### Step 0.2: Generate an Access Token
1. Click your profile picture (top right)  
2. Go to **Settings → Access Tokens**  
3. Click **New token**  
4. Select token type: **Read**  
5. Give a name (example: `colab-token`)  
6. Click **Generate**  
7. Copy the token and save it securely  

Note: Do not share your token with anyone.

---

## Activity Steps

### Step 1: Open Google Colab
1. Open Google Colab  
2. Click **New Notebook**  
3. Go to **Runtime → Change runtime type**  
4. Select **GPU** and click **Save**

---

### Step 2: Set Hugging Face Token in Google Colab
Run the following code in a new cell:

```python
import os
os.environ["HUGGINGFACE_HUB_TOKEN"] = "PASTE_YOUR_TOKEN_HERE"
````

---

### Step 3: Install Required Libraries

Run this code:

```python
!pip install diffusers transformers accelerate torch
```

---

### Step 4: Import Libraries

```python
import torch
from diffusers import StableDiffusionPipeline
```

---

### Step 5: Load the Image Generation Model

```python
model_id = "runwayml/stable-diffusion-v1-5"

pipe = StableDiffusionPipeline.from_pretrained(
    model_id,
    torch_dtype=torch.float16
)

pipe = pipe.to("cuda")
```

Wait until the model finishes downloading.

---

### Step 6: Generate an Image

```python
prompt = "A futuristic robot learning artificial intelligence, digital art"

image = pipe(prompt).images[0]
image
```

---

### Expected Output

* An AI-generated image based on the given text prompt
* The image will be displayed below the code cell

---

### Learning Outcomes

* Create and use a Hugging Face access token
* Use Google Colab with GPU support
* Run a pretrained image generation model
* Understand text-to-image generation workflow

---

### Submission Requirements

* Screenshot of the generated image
* Text prompt used
* Confirmation that a Hugging Face token was created
