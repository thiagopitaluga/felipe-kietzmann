# Estudo de viabilidade | Brasil → Estados Unidos

Apresentação web estática e bilíngue para discussão executiva da operação Felipe / Onal Gallant / Let's Grow. O site usa HTML, CSS e JavaScript sem dependência de API paga. Publicação na Vercel: diretório raiz deste projeto, sem etapa de build.

## Executar

```powershell
python -m http.server 8000
```

Abra `http://localhost:8000`. A troca de idioma é feita no botão PT/EN. A impressão do navegador gera uma versão em PDF. Dados e listas para atualização estão em `data/`.

## Modelo

`app.js` contém os textos e a função `calculate()`. Os quatro cenários são hipóteses. Receita bruta de Felipe = contratos esperados × honorários em USD × câmbio × participação. O caixa simulado deduz a alíquota de tributos informada pelo usuário, inicialmente zero por falta de parâmetro confirmado. Custo total = mídia + agência + outros custos. O gráfico acumula recebimentos após os atrasos de fechamento e cobrança informados. As taxas são médias probabilísticas, portanto o número esperado de contratos pode ser fracionário.

## Fontes e limitações

Veja `STUDY.md` e `data/evidence.csv`. Volumes de busca, CPC, concorrência publicitária e CAC real dependem da conta do Google Ads e do piloto. O site não apresenta esses números como fatos. Verifique situação migratória, regras de publicidade e remuneração antes do lançamento.

## Publicação

```powershell
vercel deploy --prod -y
```

O domínio `felipe-kietzmann.vercel.app` deve ser atribuído ao projeto dentro da conta Vercel.
