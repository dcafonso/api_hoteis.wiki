**# 1. Consultar Hotéis**

Possíveis parâmetros de consulta:
 cidade ⇒ Filtrar hotéis pela cidade escolhida. Padrão: Vazio
 estrelas_min ⇒ Avaliações mínimas de hotéis de 0 a 5. Padrão: 0
 estrelas_max ⇒ Avaliações máximas de hotéis de 0 a 5. Padrão: 5
 diaria_min ⇒ Valor mínimo da diária do hotel. Padrão: 0
 diaria_max ⇒ Valor máximo da diária do hotel. Padrão: 99999
 limit ⇒ Quantidade máxima de elementos exibidos por página. Padrão: 50
 offset ⇒ Quantidade de elementos pular (geralmente múltiplo de limit). Padrão: 0

**GET** - **/hoteis**
Ex: /hoteis/?estrelas_min=4.5&diaria_max=600

**GET - /hoteis/{hotel_id} - **  
Ex: /hoteis/bravo

**GET - /hoteis/hotel_id_inexistente**
retorno: {"message": "Hotel not found!"}
status code 404

**POST - /hoteis/{hotel_id}**

Header
Content-Type - application/json
Authorization - Bearer {token_acesso}

Request Body
{
    "nome": "Nome do Hotel",
    "estrelas": 4.1,
    "diaria": 199.99,
    "cidade": "São Paulo",
    "site_id": {site_id}
}

Status Code - 201 Created; 401 Unauthorized

/hoteis/{id_existente}
retorno: {"message": "Hotel already exists!"}
Status Code - 400 Bad Request

**PUT - /hoteis/{hotel_id}**

Header
Content-Type - application/json
Authorization - Bearer {token_acesso}

Request Body
{
    "nome": "Nome do Hotel",
    "estrelas": 4.1,
    "diaria": 199.99,
    "cidade": "São Paulo",
    "site_id": {site_id}
}

Status Code - 200 Ok; 201 Created; 404 Not Found; 401 Unauthorized

**DELETE - /hoteis/{hotel_id}**

Header
Authorization - Bearer {token_acesso}

Status Code - 200 OK; 404 Not Found; 401 Unauthorized