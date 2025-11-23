# 🎵 Bands API - Documentação

## 📋 Visão Geral
API RESTful para gerenciamento de bandas musicais desenvolvida em Laravel.

**Base URL:** `http://localhost:8000/api`

## 🚀 Endpoints

### 1. 📜 Listar Todas as Bandas
**GET** `/bands`

**Descrição:** Retorna todas as bandas cadastradas no sistema.

**Resposta de Sucesso:**
```json
[
  {
    "id": 1,
    "name": "dream theater",
    "gender": "progressivo"
  },
  {
    "id": 2,
    "name": "megadeth", 
    "gender": "trash metal"
  }
]
```

### 2. 🔍 Buscar Banda por ID
**GET** `/bands/{id}`

**Parâmetros:**
- `id` (integer, obrigatório) - ID da banda

**Exemplo:** `GET /bands/1`

**Resposta de Sucesso:**
```json
{
  "id": 1,
  "name": "dream theater",
  "gender": "progressivo"
}
```

**Resposta de Erro (404):**
```json
{
  "message": "Not Found"
}
```

### 3. 🎸 Buscar Bandas por Gênero
**GET** `/bands/gender/{gender}`

**Parâmetros:**
- `gender` (string, obrigatório) - Gênero musical

**Exemplo:** `GET /bands/gender/heavy%20metal`

**Resposta de Sucesso:**
```json
[
  {
    "id": 3,
    "name": "dio",
    "gender": "heavy metal"
  },
  {
    "id": 4, 
    "name": "metallica",
    "gender": "heavy metal"
  }
]
```

### 4. ➕ Criar Nova Banda
**POST** `/bands/store`

**Headers:**
- `Content-Type: application/json`
- `Accept: application/json`

**Body:**
```json
{
  "id": 6,
  "name": "Iron Maiden",
  "gender": "heavy metal"
}
```

**Regras de Validação:**
- `id` - numérico (opcional)
- `name` - obrigatório, mínimo 3 caracteres

**Resposta de Sucesso:**
```json
{
  "id": 6,
  "name": "Iron Maiden",
  "gender": "heavy metal"
}
```

## 🎯 Exemplos de Uso

### Usando cURL:
```bash
# Buscar todas as bandas
curl -X GET http://localhost:8000/api/bands

# Buscar banda por ID
curl -X GET http://localhost:8000/api/bands/1

# Buscar por gênero
curl -X GET "http://localhost:8000/api/bands/gender/heavy%20metal"

# Criar nova banda
curl -X POST http://localhost:8000/api/bands/store \
  -H "Content-Type: application/json" \
  -d '{"id": 6, "name": "Iron Maiden", "gender": "heavy metal"}'
```

### Usando JavaScript Fetch:
```javascript
// Buscar todas as bandas
const response = await fetch('http://localhost:8000/api/bands');
const bands = await response.json();

// Criar nova banda
const newBand = await fetch('http://localhost:8000/api/bands/store', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    id: 6,
    name: 'Iron Maiden',
    gender: 'heavy metal'
  })
});
```

## 📊 Dados Existentes

A API vem com 5 bandas pré-cadastradas:

| ID | Nome | Gênero |
|----|------|---------|
| 1 | dream theater | progressivo |
| 2 | megadeth | trash metal |
| 3 | dio | heavy metal |
| 4 | metallica | heavy metal |
| 5 | barões da pisadinha | tecno forró |

## ⚠️ Códigos de Status HTTP

- `200` - Sucesso
- `201` - Criado com sucesso
- `404` - Banda não encontrada
- `422` - Erro de validação
- `500` - Erro interno do servidor

## 🔧 Configuração do Projeto

### Pré-requisitos:
- PHP 8.0+
- Laravel 10+
- Composer

### Instalação:
```bash
# Clonar projeto
git clone https://github.com/OsmarBaia/dio-laravel-api

# Instalar dependências
composer install

# Executar servidor
php artisan serve
```

### Estrutura do Controller:
```php
BandController.php
├── getAll() - GET /bands
├── getById($id) - GET /bands/{id}
├── getBandsByGender($gender) - GET /bands/gender/{gender}
├── store(Request $request) - POST /bands/store
└── getBands() - Método protegido com dados mock
```

## 🛠️ Tecnologias Utilizadas

- **Backend:** Laravel 10
- **PHP:** 8.0+
- **Testes:** Bruno, Postman, Insomnia
- **Formato de Dados:** JSON

## 📝 Notas Importantes

1. Os dados estão atualmente mockados no método `getBands()`
2. Para produção, recomenda-se implementar:
   - Banco de dados real
   - Autenticação
   - Paginação
   - Cache
3. O endpoint `store` atualmente retorna os dados validados, mas não persiste
