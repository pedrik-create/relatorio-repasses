# relatorio-repasses
Calculadora de salário líquido a pagar considerando dias trabalhados, bonificações e descontos.

## Detalhamento:
  A calculadora serve para gerar o relatório mensal de repasses líquidos ao trabalhador. Para tal ela considera o mês e ano do execício e os dias úteis de trabalho para calcular os repasses individuais do trabalhador que vai considerar os dias de fato trabalhados pelo colaborador, as taxas de desconto de INSS, Transporte e IRPF, e adicionais de bonificação. 
  
---
## Funcionamento:
  Ao executar o código, a calculadora solicitará para que preencha o mês, o ano e a quantidade de dias úteis do exercício; 
  Em seguida ele seguirá para o cadastro do trabalhador em que solicitará o nome, a Chave Pix para transferência, os dias de fato trabalhados, a taxa em % dos descontos de INSS, Transporte e IRPF e o valor de bonificação, analisados de maneira individual; 
  Nesse momento você pode cadastrar novos colaboradores e seguir os passos de cadastramento ou não e assim seguir para a geração do relatório de repasses, que culiminará com um arquivo .txt com o resumo de valores por colaborador e informações de transferência, que pode por exemplo ser encaminhado para o setor financeiro da sua organização.
  
---
## Atenção: 
### 1. Limitações do Código: 
- O código considera que todos os trabalhadores possuem a mesma quantidade de dias úteis de trabalho no mês. Esse cenário não reflete a realidade de todas as empresas brasileiras e por isso o critério deve ser analisado com atenção antes de usar;
- Os descontos são sempre processados em porcentagem enquanto a bonificação é sempre em valor.

### 2. Caminho para Armazenar o Relatório:
Para que seja possível salvar o relatório, será necessário alterar a váriavel "caminho_saida", inserindo o caminho correto que o código precisará percorrer para chegar ao resultado desejado. 

---
## Como Executar:

1. Baixar ou clonar o repositório
2. Utilizar o terminal para abrir o repositório 
3. Utilizar o comando chmod +x executor.sh para torná-lo executável 
4. Utilizar o comando chmod +x calculadora.py para torná-lo executável 
5. Utilizar o comando ./executor.sh para executá-lo
