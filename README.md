# Simulado Vestibulinho Etec

Página única (`index.html`) que lê as provas da pasta `provas/`.

## Publicar no GitHub Pages
1. Suba o conteúdo desta pasta para um repositório.
2. Settings > Pages > Branch `main`, pasta `/ (root)`.

## Adicionar uma prova
1. Coloque o JSON da prova em `provas/` (ex.: `provas/etec-2027-1s.json`).
2. Inclua uma linha em `provas/index.json`:
   `{ "id": "2027_1S", "titulo": "1º Semestre 2027", "arquivo": "etec-2027-1s.json" }`

Sem mexer no repositório, também dá para usar o botão **Importar prova (JSON)** na tela inicial
(fica guardada só no navegador daquele aparelho).

## Formato de uma prova
```json
{
  "id": "2027_1S",
  "titulo": "1º Semestre 2027",
  "exame": "29/11/2026",
  "prova": "Vestibulinho Etec - 1º Semestre 2027",
  "textosBase": { "T1": "Texto usado por várias questões" },
  "questoes": [
    {
      "id": "ETEC-2027-1S-Q01",
      "numero": 1,
      "area": "Matemática",
      "assunto": "Porcentagem",
      "contextoBase": "T1",
      "contexto": "Complemento opcional desta questão",
      "enunciado": "Texto da pergunta",
      "alternativas": { "A": "...", "B": "...", "C": "...", "D": "...", "E": "..." },
      "gabarito": "C",
      "comentario": "Explicação"
    }
  ]
}
```
- Obrigatórios: `id` da prova, `questoes`, e em cada questão `id`, `enunciado`, `alternativas` (A a E) e `gabarito`.
- `id` só aceita letras, números e `_ . : -`, e **não deve mudar** depois (o histórico usa esse id).
- `contextoBase` e `textosBase` são opcionais.

## Testar no computador
`fetch` não funciona abrindo o arquivo direto (file://). Use um servidor local, ex.: `python3 -m http.server`, e abra http://localhost:8000.
