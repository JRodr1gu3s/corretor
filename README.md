# ⚠️ Corretor ao Vivo - Fluxo Contínuo [Versão Alpha]

> **Status do Projeto:** ⚙️ Em desenvolvimento / Versão Alpha Experimental  
> Esta é a primeira versão funcional (Mínimo Produto Viável) criada para testar um novo conceito de digitação assistida que não interrompe o ritmo do escritor.

Diferente dos corretores comuns (Word, WhatsApp), que usam linhas vermelhas ou janelas flutuantes que travam a linha de raciocínio, este projeto testa uma dinâmica diferente: você digita seu rascunho em uma caixa isolada e a versão corrigida, limpa e padronizada é montada ao vivo em outra tela.

SSSSSSSSSS

## 🗺️ O Layout Alpha (Baseado no meu Protótipo)

O design foi estruturado em blocos simples para validar a divisão visual:
* **Dicas! (Esquerda Superior):** Painel onde o algoritmo avisa se você estiver repetindo muitas palavras.
* **Seu Texto (Esquerda Inferior):** Caixa com borda escura onde o usuário digita livremente.
* **Texto Corrigido (Direita):** Tela que exibe o resultado final com as correções aplicadas.

SSSSSSSSSS

## 🛠️ Tecnologias Utilizadas nesta Fase

Para manter o projeto leve e focado no aprendizado da lógica, usei a base pura da web:
* **HTML5 & CSS3:** Estrutura de blocos e estilização em tons de azul baseados no desenho inicial.
* **JavaScript Puro (Vanilla JS):** Toda a inteligência de captura de teclado e processamento de texto.

SSSSSSSSSS

## 🧠 Soluções Implementadas neste Alpha

Para esta primeira versão rodar sem travar (*lag*) e corrigir os erros principais, criei três mecânicas no JavaScript:
1.  **Dicionário Dinâmico:** O app faz um `fetch` inicial e carrega milhares de palavras do português vindas de um arquivo público na internet.
2.  **Filtro de Levenshtein Otimizado:** O algoritmo matemático que calcula a distância entre as palavras foi otimizado para olhar apenas termos que começam com a mesma letra que o usuário digitou, economizando processamento.
3.  **Ajuste de Acentuação e Maiúsculas:** Se você digitar palavras comuns sem acento ("nao", "voce"), o sistema recupera o acento original da palavra no texto da direita. Além disso, ele identifica o ponto final (`.`) e força a próxima letra a ser Maiúscula.

SSSSSSSSSS

## 🛠️ Limitações Conhecidas & Próximos Passos (Roadmap)

Como o projeto está em **Fase Alpha**, ainda existem comportamentos que serão corrigidos nas próximas versões:
* [ ] **Ajuste de Cursor:** Ao corrigir uma palavra no meio do texto, o foco pode saltar para o final.
* [ ] **Pontuações Complexas:** Melhorar a leitura de travessões, parênteses e exclamações.
* [ ] **Banco de Dados Local:** Criar um arquivo próprio de palavras para não depender da velocidade da URL externa.
