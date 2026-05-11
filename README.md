# FIESNA — Ferramenta de Identificação do Estado do SNA e Direcionamento de Aula Prática

Ferramenta interativa que identifica o estado do Sistema Nervoso Autônomo (SNA) do aluno e indica qual aula prática de regulação do Yoga com Neurociência é mais adequada.

## O que é a FIESNA?

A **FIESNA** é um questionário simples com **6 perguntas**:
- **4 perguntas** sobre o estado atual (escala 0-10): ativação, energia, estabilidade, respiração
- **2 perguntas** sobre contexto recente (múltipla escolha): qualidade do sono e carga dos últimos dias

A ferramenta calcula automaticamente qual é o **estado dominante** do SNA e **recomenda uma das 4 aulas práticas de regulação**:
- **Aula Prática de Desaceleração** — para ativação excessiva
- **Aula Prática de Restauração** — para exaustão
- **Aula Prática de Ativação Regulada** — para baixa ativação
- **Aula Prática de Estabilização** — para oscilação/instabilidade

## Como funciona?

1. O aluno responde as 6 perguntas
2. O algoritmo (JavaScript) identifica o sinal mais baixo
3. A ferramenta retorna o resultado instantaneamente
4. **Sem armazenamento de dados** — cada sessão é independente

## Hospedagem

A FIESNA está hospedada em **GitHub Pages**:

```
https://yogin-academy.github.io/iyn-fiesna
```

## Como fazer o upload ao GitHub

### Passo 1: Criar o repositório

1. Acesse [github.com](https://github.com) e faça login na conta `yogin-academy`
2. Clique em **"+"** (canto superior direito) → **"New repository"**
3. Preencha:
   - **Repository name:** `iyn-fiesna`
   - **Description:** *Ferramenta de Identificação do Estado do SNA e Direcionamento de Aula Prática*
   - **Public** (deixe marcado)
4. Clique em **"Create repository"** (deixe vazio, sem README ou .gitignore)

### Passo 2: Fazer upload dos arquivos

Na página do novo repo, você verá uma zona para fazer upload. Clique em **"uploading an existing file"** e:

1. Arraste ou selecione `index.html`
2. Arraste ou selecione `README.md`
3. Clique em **"Commit changes"**

Pronto! Os arquivos estão no GitHub.

### Passo 3: Ativar GitHub Pages

1. Na página do repositório, clique em **Settings** (engrenagem)
2. No menu à esquerda, clique em **Pages**
3. Em "Build and deployment" → "Source", selecione **Deploy from a branch**
4. Em "Branch", selecione **main** e **/root**
5. Clique em **Save**
6. Aguarde 2-3 minutos — a ferramenta estará acessível em:

```
https://yogin-academy.github.io/iyn-fiesna
```

Pronto! ✅

## Arquivos inclusos

- `index.html` — ferramenta completa (HTML + CSS + JavaScript em um arquivo)
- `README.md` — este arquivo de documentação

## Cores utilizadas

A ferramenta usa as cores da marca YogIN® Academy:

| Uso | Cor |
|---|---|
| Primária | `#04bf9d` (verde) |
| Escura | `#02732a` (verde escuro) |
| Vermelha (escala) | `#C0392B` |
| Laranja (escala) | `#E67E22` |
| Amarelo (escala) | `#F1C40F` |

## Integração no Hotmart

Para integrar a FIESNA no curso na plataforma Hotmart, use um **iframe**:

```html
<iframe src="https://yogin-academy.github.io/iyn-fiesna" width="100%" height="800" frameborder="0" style="border-radius: 8px;"></iframe>
```

## Sobre a ferramenta

- **Não é diagnóstico clínico** — é um apoio à decisão
- **Sem persistência de dados** — nenhuma resposta é armazenada
- **100% responsivo** — funciona em desktop, tablet e mobile
- **Client-side** — tudo funciona no navegador, sem backend necessário

## Documentação técnica

Para entender o algoritmo e a lógica da FIESNA em detalhes, consulte os arquivos no workspace:
- `iyn-fiesna-1-especificacao.md` — especificação técnica completa
- `iyn-fiesna-2-raciocinio.md` — raciocínio metodológico
- `iyn-fiesna-3-dimensoes.md` — lógica das dimensões
