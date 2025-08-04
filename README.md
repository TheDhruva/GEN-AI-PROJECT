# 💼 AI Resume & Cover Letter Generator  
**Craft personalized, professional resumes and cover letters using AI.**  
Built using Gradio + Python + OpenRouter (LLMs like Gemini/Mixtral)

---

## 🚀 Live Demo  
[🔗 Try It Now](https://ea3d899689e1ff4600.gradio.live)
*Add your deployment link if hosted (Streamlit, Hugging Face, etc.)*

---

## 🧠 About the Project

**AI Resume & Cover Letter Generator** is a smart web app that instantly
creates an ATS-friendly resume and a tailored cover letter based on your 
personal input. No templates, no manual formatting—just clean, job-ready
documents generated using powerful AI models.

Perfect for:
- Students and freshers
- Professionals applying for jobs
- Anyone looking for fast, customized career docs

---

## 🔧 Tech Stack

| Technology       | Purpose                          |
|------------------|----------------------------------|
| Python           | Core logic and backend           |
| Gradio           | User interface                   |
| OpenRouter API   | Access to Gemini/Mixtral LLM     |
| python-docx      | Word document generation         |
| Google Colab     | Development environment          |

---

## ⚙️ Features

- ✅ Real-time generation of both resume and cover letter
- ✅ Personalized output based on user input
- ✅ Clean, professional, ATS-optimized formatting
- ✅ Download as `.docx` files
- ✅ Built-in Gradio UI – no frontend setup needed

---

## 📸 Preview

> *(Add your screenshot or demo GIF here if available)*  
> Example:  
> ![App Preview](https://your-image-link.com)

---

## 🧩 How It Works

1. **User Input**:  
   - Name, Email, Phone  
   - Education & Experience  
   - Skills, Target Job Role, Career Goals

2. **Prompt Creation**:  
   - Generates two prompts: one for the resume, one for the cover letter

3. **AI Generation**:  
   - Prompts are sent to OpenRouter (Gemini/Mixtral LLM)  
   - Output is parsed and displayed

4. **Document Export**:  
   - Text is saved into two downloadable `.docx` files using `python-docx`
