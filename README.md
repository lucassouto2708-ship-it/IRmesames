# Relatório de Pagamentos — Retenção de IR PJ

Página única (`index.html`) que lê o CSV de pagamentos (ou um XLSX já alterado) e gera o relatório em XLSX com ENQUADRAMENTO, CNAE, ALIQUOTA e VALOR IR PJ.

## Como usar

1. Abra a página no navegador.
2. Arraste o CSV ou o XLSX.
3. Aguarde a consulta dos CNPJs e confira os pendentes.
4. Escolha o mês (ou todos), digite o município e baixe.

## Privacidade

O arquivo é processado no navegador. Só os números de CNPJ são enviados a BrasilAPI, Minha Receita ou CNPJ.ws. **Não coloque CSVs ou planilhas neste repositório:** eles têm dados de credores.

## Atenção

- A alíquota vem da tabela CNAE do projeto IRnotas; bancos, cooperativas de crédito e financeiras usam 2,4%.
- A opção pelo Simples é a situação atual, não a da data do pagamento.
- É uma ferramenta de conferência; não substitui a análise do contador.
