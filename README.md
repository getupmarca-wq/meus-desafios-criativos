

# Casos de Teste e Prompts Estruturados para QA

Este repositório reúne um **template de prompt estruturado** para gerar casos de teste com Inteligência Artificial com foco em regras de negócio reais, além de exemplos práticos aplicados aos domínios de **Clínicas (Agendamento e Cancelamento)** e **Compras (Entrada de Pedido)**.

O objetivo é evitar casos de teste genéricos ou alucinações da IA (como campos, telas e mensagens inventadas), garantindo cobertura explícita de **Caminho feliz**, **Caminho alternativo**, **Erro e validação** e **Borda**.

---

## 📁 Conteúdo do Repositório

* **`casos_de_teste_e_prompts.md`** — Documentação completa contendo:
  1. Template base de prompt estruturado.
  2. Prompt preenchido e 6 casos de teste para **Entrada de Pedido de Compra** (nome do usuário, endereço, tempo de espera e tempo de transporte).
  3. Pontos ambíguos levantados e 10 casos de teste para **Agendamento de Consulta** (aplicativo de clínica).
  4. Pontos ambíguos levantados e 8 casos de teste para **Cancelamento de Consulta** (aplicativo de clínica).

---

## 🚀 Como Usar o Template de Prompt

1. Abra o arquivo `casos_de_teste_e_prompts.md`.
2. Copie o **Template Base de Prompt Estruturado**.
3. Preencha os campos entre colchetes `[ ]` com as informações reais da sua funcionalidade:
   * **Contexto e Perfil:** o que a feature faz e quem pode executá-la.
   * **Regras de Negócio:** obrigatoriedade, formatos, limites numéricos/datas, permissões e mensagens exatas (se já definidas).
   * **Restrições:** mantenha a seção de "o que não fazer" para impedir que a IA invente comportamentos ou escreva resultados esperados vagos.
4. Cole o prompt preenchido na sua ferramenta de IA para obter a tabela em Markdown pronta para uso ou importação em ferramentas de gestão de testes.

---

## 🧪 Categorias de Teste Cobertas

| Categoria | O que valida |
| :--- | :--- |
| **Caminho feliz** | Execução completa do fluxo principal sem erros, respeitando todas as regras. |
| **Caminho alternativo** | Variações válidas (ex.: remarcar em vez de agendar, editar antes de confirmar, desistir do cancelamento). |
| **Erro e validação** | Violações diretas de cada regra de negócio listada (campos obrigatórios, limites e bloqueios). |
| **Borda** | Valores no limite exato (mínimo/máximo) e imediatamente fora da faixa (ex.: `2h00` vs. `1h59`, 4ª consulta). |

---

## 📋 Formato Padrão das Tabelas

Todos os casos de teste seguem o padrão em Markdown:

```markdown
| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CT-01 | ... | ... | ... | 1. ...<br>2. ... | ... |
```

---

## 🤝 Contribuição

Sinta-se à vontade para abrir uma *issue* ou enviar um *pull request* com novos templates de prompt ou exemplos de casos de teste adaptados para outros domínios de negócio.
