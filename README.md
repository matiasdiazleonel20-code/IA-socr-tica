# Tutor socrático de Derecho

App que guía la lectura y redacción jurídica con preguntas, sin entregar respuestas.

## Publicarla
1. Crea una clave en https://aistudio.google.com/api-keys
2. Sube estos archivos a un repositorio de GitHub.
3. En https://share.streamlit.io crea una app con ese repositorio y `app.py`.
4. En "Advanced settings > Secrets" pega: `GEMINI_API_KEY = "tu-clave"`

## Probarla en tu computador
Crea `.streamlit/secrets.toml` con la misma línea y ejecuta:

    pip install -r requirements.txt
    streamlit run app.py
