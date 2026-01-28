from IPython.display import HTML

# --- Variables para editar el contenido del blog --- #
blog_title = "El Fascinante Mundo de la Programación"
author_name = "[Tu Nombre Aquí]"
post_date = "28 de Octubre de 2023"

# Contenido del primer párrafo
paragraph1 = "¡Hola a todos! Este es mi primer post en este nuevo formato editable. Aquí puedes introducir el tema principal de tu artículo y captar la atención de tus lectores."

# Contenido del segundo título y párrafo
section_title = "Explorando Nuevas Tecnologías"
section_content = "En esta sección, podemos profundizar en cualquier tema que te interese. Por ejemplo, podríamos hablar sobre el aprendizaje automático, desarrollo web, o incluso consejos para mejorar tu productividad. ¡La flexibilidad es la clave!"

# Contenido del tercer título y párrafo
conclusion_title = "¡Anímate a Crear!"
conclusion_content = "Espero que este formato te sea útil para escribir tus propios posts. No dudes en experimentar con el contenido y los ejemplos de código. Si tienes preguntas o sugerencias, ¡déjalas en los comentarios!"

# --- Estructura HTML del blog --- #
blog_post_html = f"""
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{blog_title}</title>
    <style>
        body {{
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
            background-color: #f4f4f4;
            color: #333;
        }}
        .container {{
            max-width: 800px;
            margin: auto;
            background: #fff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }}
        h1 {{
            color: #2c3e50;
            text-align: center;
            margin-bottom: 20px;
        }}
        .post-meta {{
            text-align: center;
            font-size: 0.9em;
            color: #777;
            margin-bottom: 30px;
            border-bottom: 1px solid #eee;
            padding-bottom: 15px;
        }}
        .post-content p {{
            margin-bottom: 1em;
            text-align: justify;
        }}
        .post-content h2 {{
            color: #34495e;
            margin-top: 30px;
            margin-bottom: 15px;
        }}
        footer {{
            text-align: center;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid #eee;
            color: #777;
            font-size: 0.8em;
        }}
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>{blog_title}</h1>
        </header>
        <div class="post-meta">
            Publicado por <span style="font-weight: bold;">{author_name}</span> el <time datetime="2023-10-27">{post_date}</time>
        </div>
        <div class="post-content">
            <p>{paragraph1}</p>
            
            <h2>{section_title}</h2>
            <p>{section_content}</p>
            
            <p>Por ejemplo, si este blog fuera sobre programación en Python, aquí podría incluir un pequeño fragmento de código:</p>
<pre><code>
def saludar(nombre):
    return f"¡Hola, {{nombre}}! Bienvenido a mi blog."

print(saludar("Lector"))
</code></pre>
            
            <h2>{conclusion_title}</h2>
            <p>{conclusion_content}</p>
        </div>
        <footer>
            <p>&copy; 2023 Mi Blog. Todos los derechos reservados.</p>
        </footer>
    </div>
</body>
</html>
"""

HTML(blog_post_html)
