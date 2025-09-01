# API Escola - Django Rest Framework

Uma API REST completa para gerenciamento de cursos e avaliações, desenvolvida com Django e Django REST Framework.

## 📋 Sobre o Projeto

Esta API permite o gerenciamento de cursos online e suas respectivas avaliações, oferecendo endpoints para criar, listar, atualizar e deletar cursos e avaliações de estudantes.

## 🚀 Funcionalidades

- **Gerenciamento de Cursos**: CRUD completo para cursos
- **Sistema de Avaliações**: Avaliações vinculadas aos cursos
- **Autenticação por Token**: Sistema de autenticação seguro
- **Paginação**: Controle de paginação nas listagens
- **Rate Limiting**: Controle de taxa de requisições
- **Duas versões da API**: v1 e v2 com diferentes abordagens

## 🛠️ Tecnologias Utilizadas

- **Django** 5.2.5
- **Django REST Framework** 3.16.1
- **Django Filter** 25.1
- **SQLite** (banco de dados padrão)
- **Token Authentication**

## 📁 Estrutura do Projeto

```
escola/
├── cursos/                 # App principal
│   ├── migrations/        # Migrações do banco
│   ├── models.py         # Modelos de dados
│   ├── serializers.py    # Serializers para API
│   ├── views.py          # Views da API
│   ├── urls.py           # URLs do app
│   └── admin.py          # Configuração do admin
├── escola/               # Configurações do projeto
│   ├── settings.py       # Configurações Django
│   ├── urls.py           # URLs principais
│   └── wsgi.py           # Configuração WSGI
├── manage.py
└── requirements.txt
```

## 🔧 Instalação e Configuração

### Pré-requisitos
- Python 3.8+
- pip

### Passos para instalação

1. **Clone o repositório**
```bash
git clone <url-do-repositorio>
cd escola
```

2. **Crie um ambiente virtual**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate     # Windows
```

3. **Instale as dependências**
```bash
pip install -r requirements.txt
```

4. **Execute as migrações**
```bash
python manage.py makemigrations
python manage.py migrate
```

5. **Crie um superusuário (opcional)**
```bash
python manage.py createsuperuser
```

6. **Execute o servidor**
```bash
python manage.py runserver
```

A API estará disponível em `http://localhost:8000/`

## 📊 Modelos de Dados

### Curso
```python
{
    "id": 1,
    "titulo": "Django para Iniciantes",
    "url": "https://exemplo.com/curso-django",
    "criacao": "2025-01-15",
    "ativo": true,
    "avaliacoes": [1, 2, 3]
}
```

### Avaliação
```python
{
    "id": 1,
    "curso": 1,
    "nome": "João Silva",
    "email": "joao@email.com",
    "comentario": "Excelente curso!",
    "avaliacao": 4.5,
    "criacao": "2025-01-15",
    "ativo": true
}
```

## 🛣️ Endpoints da API

### API v1 (Function-Based Views)

#### Cursos
- `GET /api/v1/cursos/` - Lista todos os cursos
- `POST /api/v1/cursos/` - Cria um novo curso
- `GET /api/v1/cursos/{id}/` - Detalhes de um curso
- `PUT /api/v1/cursos/{id}/` - Atualiza um curso
- `DELETE /api/v1/cursos/{id}/` - Remove um curso

#### Avaliações
- `GET /api/v1/avaliacoes/` - Lista todas as avaliações
- `POST /api/v1/avaliacoes/` - Cria uma nova avaliação
- `GET /api/v1/avaliacoes/{id}/` - Detalhes de uma avaliação
- `PUT /api/v1/avaliacoes/{id}/` - Atualiza uma avaliação
- `DELETE /api/v1/avaliacoes/{id}/` - Remove uma avaliação

#### Avaliações por Curso
- `GET /api/v1/cursos/{curso_id}/avaliacoes/` - Lista avaliações de um curso
- `POST /api/v1/cursos/{curso_id}/avaliacoes/` - Cria avaliação para um curso

### API v2 (ViewSets)

#### Cursos
- `GET /api/v2/cursos/` - Lista todos os cursos
- `POST /api/v2/cursos/` - Cria um novo curso
- `GET /api/v2/cursos/{id}/` - Detalhes de um curso
- `PUT /api/v2/cursos/{id}/` - Atualiza um curso
- `DELETE /api/v2/cursos/{id}/` - Remove um curso
- `GET /api/v2/cursos/{id}/avaliacoes/` - Lista avaliações de um curso específico

#### Avaliações
- `GET /api/v2/avaliacao/` - Lista todas as avaliações
- `POST /api/v2/avaliacao/` - Cria uma nova avaliação
- `GET /api/v2/avaliacao/{id}/` - Detalhes de uma avaliação
- `PUT /api/v2/avaliacao/{id}/` - Atualiza uma avaliação
- `DELETE /api/v2/avaliacao/{id}/` - Remove uma avaliação

## 🔐 Autenticação

A API utiliza **Token Authentication**. Para acessar endpoints protegidos:

1. **Obtenha um token** (através do Django Admin ou endpoint de login)
2. **Inclua o token no header** das requisições:
```bash
Authorization: Token seu_token_aqui
```

### Exemplo de requisição autenticada:
```bash
curl -H "Authorization: Token seu_token_aqui" http://localhost:8000/api/v1/cursos/
```

## ⚙️ Configurações da API

### Paginação
- **Página padrão**: 1 item por página
- **Parâmetros**: `?page=1&page_size=10`

### Rate Limiting
- **Usuários anônimos**: 5 requisições/minuto
- **Usuários autenticados**: 10 requisições/minuto

### Permissões
- **Leitura**: Livre para todos
- **Escrita**: Apenas usuários autenticados

## 📝 Exemplos de Uso

### Criar um curso
```bash
curl -X POST http://localhost:8000/api/v1/cursos/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Token seu_token" \
  -d '{
    "titulo": "Python Avançado",
    "url": "https://exemplo.com/python-avancado"
  }'
```

### Criar uma avaliação
```bash
curl -X POST http://localhost:8000/api/v1/avaliacoes/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Token seu_token" \
  -d '{
    "curso": 1,
    "nome": "Maria Santos",
    "email": "maria@email.com",
    "comentario": "Curso muito bom!",
    "avaliacao": 4.8
  }'
```

## 🧪 Testando a API

### Com curl
```bash
# Listar cursos
curl http://localhost:8000/api/v1/cursos/

# Listar avaliações
curl http://localhost:8000/api/v1/avaliacoes/
```

### Com Django Admin
Acesse `http://localhost:8000/admin/` para gerenciar dados através da interface administrativa.

### Com Django REST Framework Browsable API
Acesse os endpoints diretamente no navegador para uma interface interativa.

## 🚀 Deploy

Para deploy em produção, considere:

1. **Configurar variáveis de ambiente** para settings sensíveis
2. **Usar PostgreSQL** ou outro banco robusto
3. **Configurar STATIC_ROOT** e MEDIA_ROOT
4. **Desabilitar DEBUG** em produção
5. **Configurar ALLOWED_HOSTS**
6. **Usar HTTPS** em produção

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 📞 Contato

Para dúvidas ou sugestões, abra uma issue no repositório.

---

**Desenvolvido com ❤️ usando Django REST Framework**
