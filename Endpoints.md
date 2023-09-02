### Projeto
- `GET /projetos/`: Lista todos os projetos
- `POST /projetos/`: Cria um novo projeto
- `GET /projetos/{id}/`: Detalhes de um projeto
- `PUT /projetos/{id}/`: Atualiza um projeto
- `DELETE /projetos/{id}/`: Deleta um projeto

### Projeto-Membros
- `GET /projetos/{projeto_id}/membros/`: Lista todos os membros de um projeto específico
- `POST /projetos/{projeto_id}/membros/`: Adiciona um novo membro a um projeto específico
- `DELETE /projetos/{projeto_id}/membros/{membro_id}/`: Remove um membro de um projeto específico

### Links
- `GET /links/`: Lista todos os links
- `POST /links/`: Cria um novo link
- `GET /links/{id}/`: Detalhes de um link
- `PUT /links/{id}/`: Atualiza um link
- `DELETE /links/{id}/`: Deleta um link

### Novidades
- `GET /novidades/`: Lista todas as novidades
- `POST /novidades/`: Cria uma nova novidade
- `GET /novidades/{id}/`: Detalhes de uma novidade
- `PUT /novidades/{id}/`: Atualiza uma novidade
- `DELETE /novidades/{id}/`: Deleta uma novidade

### Membros
- `GET /membros/`: Lista todos os membros
- `POST /membros/`: Cria um novo membro
- `GET /membros/{id}/`: Detalhes de um membro
- `PUT /membros/{id}/`: Atualiza um membro
- `DELETE /membros/{id}/`: Deleta um membro

### Membro-Links
- `GET /membros/{membro_id}/links/`: Lista todos os links de um membro específico
- `POST /membros/{membro_id}/links/`: Adiciona um novo link a um membro específico
- `PUT /membros/{membro_id}/links/{link_id}/`: Atualiza um link de um membro específico
- `DELETE /membros/{membro_id}/links/{link_id}/`: Deleta um link de um membro específico

### Publicações
- `GET /publicações/`: Lista todas as publicações
- `POST /publicações/`: Cria uma nova publicação
- `GET /publicações/{id}/`: Detalhes de uma publicação
- `PUT /publicações/{id}/`: Atualiza uma publicação
- `DELETE /publicações/{id}/`: Deleta uma publicação
