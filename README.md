# Alura Space

Galeria de imagens do espaço feita com Django, desenvolvida como projeto acadêmico e orientado da Alura.

## Funcionalidades

- Cadastro, login e logout
- Galeria com busca
- Administração das fotos pelo `/admin`

## Tecnologias

Python, Django, HTML, CSS e SQLite

## Como rodar (Windows)

Crie um arquivo `.env` com `SECRET_KEY=sua-chave` e rode:

```
py -m venv venv
venv\Scripts\activate
pip install -r requirements.txt pillow
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```