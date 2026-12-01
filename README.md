# 🎨 Text-to-Image Generator
### Bringing Imagination to Life with Artificial Intelligence

What if you could turn a simple sentence into a picture? This project explores that idea by using **Generative AI** to create images from text descriptions.

The Text-to-Image Generator is a Django-based web application that allows registered users to enter a prompt and generate an image using the pre-trained **Stable Diffusion v1.4** model.

## ✨ What Can You Do With It?

- **Create Images from Text:** Enter a description and let AI turn your words into an image.
- **User Registration:** Create an account to access the application.
- **Secure Login Flow:** Registered users can log in to use the image-generation feature.
- **AI-Powered Generation:** Generate images using the Stable Diffusion model.
- **Admin Management:** Admins can view registered users, activate accounts, and delete users.

## 🧠 How the Magic Happens

The application connects a Django web interface with a pre-trained Stable Diffusion model.

1. **Enter a Prompt:** The user writes a description of the image they want to create.
2. **Process the Request:** Django receives the submitted text.
3. **Load the AI Model:** The application uses Hugging Face Diffusers to load Stable Diffusion v1.4.
4. **Generate the Image:** PyTorch runs the model using 50 inference steps and a guidance scale of 7.5.
5. **Save the Result:** The generated image is saved in the application's media directory.
6. **Display the Result:** The result page presents the generated image along with the original prompt.

The application checks whether CUDA is available and selects the GPU when possible, otherwise using the CPU.

## 🛠️ Technologies Behind the Project

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Django | Web application and backend |
| Stable Diffusion v1.4 | Text-to-image generation |
| Hugging Face Diffusers | AI model pipeline |
| PyTorch | Deep learning and model execution |
| Transformers | Machine learning library |
| Pillow | Image handling and saving |
| NumPy | Numerical operations |
| SQLite | Django's default database, if configured |

## 📁 Project Structure

```text
Text-to-Image-Generator/
│
├── TexttoImageGeneration/
│   ├── views.py
│   └── urls.py
│
├── users/
│   ├── views.py
│   ├── models.py
│   └── forms.py
│
├── admins/
│   └── views.py
│
├── assets/
├── media/
├── manage.py
├── requirments.txt
└── README.md
```

*This is a simplified overview of the main folders and files.*

## ⚙️ Run It on Your Machine

### 1. Clone the Repository

```bash
git clone https://github.com/ThotaSiddhika/Text-to-Image-Generator.git
```

### 2. Open the Project Folder

```bash
cd Text-to-Image-Generator
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirments.txt
```

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Start the Django Server

```bash
python manage.py runserver
```

Open the local development address in your browser:

```text
http://127.0.0.1:8000/
```

**Note:** The project uses Python 3.10.2 (64-bit) according to its setup instructions. Stable Diffusion also requires downloading its model files on first use. GPU execution is recommended for better generation performance.

## 💡 What I Explored Through This Project

Building this application gave me practical exposure to connecting Generative AI with a web application. I explored how text prompts are processed, how a pre-trained diffusion model generates images, and how Django can bring AI functionality into an interactive user experience.

It also helped me understand the connection between deep learning frameworks, model pipelines, backend development, and image processing.

---

*Turning words into visuals, one prompt at a time.* ✨
