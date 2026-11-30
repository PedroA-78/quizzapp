# QuizzApp

Aplicação web interativa de página única para prática de questões, quizzes e simulados a partir de bancos de dados em formato JSON.

## Sobre o projeto

O **QuizzApp** foi desenvolvido para oferecer um ambiente de estudos direto, organizado e responsivo no navegador, permitindo carregar diferentes cadernos de questões, acompanhar o progresso em tempo real e revisar o desempenho ao final de cada sessão.

## Funcionalidades

- **Múltiplos cadernos de questões:** Carregamento dinâmico via catálogo (`provas/index.json`) ou importação manual de arquivos `.json` diretamente pela interface.
- **Modos de correção:** Feedback imediato após confirmar cada resposta (*Check*) ou exibição dos resultados apenas ao finalizar o simulado.
- **Navegação e controle:** Barra de navegação rápida entre questões, cronômetro opcional com pausa e retomada, e opção para refazer apenas as questões erradas.
- **Persistência local:** Salvamento automático da sessão em andamento e histórico cumulativo de acertos e erros por prova no `localStorage` do navegador.
- **Relatório diagnóstico:** Resumo final de desempenho com análise por área e assunto, além de comentários explicativos por questão.
- **Visual adaptável:** Suporte a tema claro e modo noturno.

## Estrutura do projeto

```text
quizzapp/
├── index.html          # Interface, estilos e lógica da aplicação
├── provas/
│   ├── index.json      # Catálogo de provas disponíveis
│   └── *.json          # Arquivos individuais com as questões
└── README.md
```


## Formato dos arquivos de prova (JSON)

Cada arquivo de questões segue uma estrutura padronizada para suportar textos-base compartilhados, contextos individuais, alternativas (A–E), gabarito e comentários:

```text
{
  "id": "EXEMPLO_01",
  "titulo": "Simulado Exemplo",
  "exame": "01/01/2026",
  "prova": "Descrição completa do caderno",
  "textosBase": {
    "T1": "Texto de apoio compartilhado entre múltiplas questões (opcional)"
  },
  "questoes": [
    {
      "id": "EX-Q01",
      "numero": 1,
      "area": "Matemática",
      "assunto": "Porcentagem",
      "contextoBase": "T1",
      "contexto": "Complemento específico da questão (opcional)",
      "enunciado": "Enunciado da questão",
      "alternativas": {
        "A": "Alternativa A",
        "B": "Alternativa B",
        "C": "Alternativa C",
        "D": "Alternativa D",
        "E": "Alternativa E"
      },
      "gabarito": "C",
      "comentario": "Resolução ou comentário explicativo"
    }
  ]
}

