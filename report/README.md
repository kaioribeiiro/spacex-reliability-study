# 📄 Relatório Técnico-Científico (LaTeX / ABNT)

Este diretório contém o código-fonte em **LaTeX** (classe `abntex2`) do relatório acadêmico final do estudo **"Evidência Estatística de Confiabilidade em Sistemas de Foguetes Reutilizáveis: Um Estudo com Dados da SpaceX"**.

---

## 🗂️ Estrutura dos Arquivos

```text
report/
├── main.tex                 # Documento principal (configuração ABNT, capa, resumo e sumário)
├── references.bib           # Base bibliográfica no formato BibTeX
└── sections/
    ├── introduction.tex     # Contextualização aeroespacial, pergunta de pesquisa e objetivos
    ├── methodology.tex      # Arquitetura ETL, dicionário de dados e métodos estatísticos
    ├── results.tex          # Resultados empíricos e figuras das 4 dimensões analíticas
    ├── discussion.tex       # Discussão integrada, viés temporal, viés de seleção e limitações
    └── conclusion.tex       # Conclusões finais, contribuições e trabalhos futuros
```

---

## 🛠️ Como Compilar o PDF

### Opção 1: Localmente (TeX Live / MiKTeX)
Certifique-se de ter uma distribuição LaTeX com suporte ao pacote `abntex2` instalada. No terminal, a partir da pasta `report/`, execute:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

> **Nota:** O arquivo `main.tex` referencia automaticamente os gráficos do diretório `../graphs/` por meio da diretiva `\graphicspath{{../graphs/}}`.

### Opção 2: Overleaf
1. Crie um novo projeto no [Overleaf](https://www.overleaf.com/).
2. Faça upload dos arquivos de `report/` e da pasta `graphs/`.
3. Ajuste `\graphicspath{{graphs/}}` (caso `graphs/` esteja no mesmo nível de `main.tex`) e clique em **Recompile**.
