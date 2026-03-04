notepad README.txt
```

Cola esse conteúdo e personaliza com suas palavras:
```
PROJETO FINAL — Docker
Desenvolvido por: Lucas

DESCRIÇÃO:
Site pessoal rodando em container Nginx com banco de dados PostgreSQL.

COMO RODAR:
1. Instale o Docker Desktop
2. Clone ou baixe o projeto
3. Abra o terminal na pasta do projeto
4. Rode: docker compose up -d
5. Acesse: http://localhost:8080

SERVIÇOS:
- site: Nginx com página HTML personalizada (porta 8080)
- banco: PostgreSQL com volume persistente (porta 5432)

COMANDOS ÚTEIS:
- Subir:   docker compose up -d
- Parar:   docker compose down
- Logs:    docker compose logs