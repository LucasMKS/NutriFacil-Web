# NutriFácil Web

Interface do projeto acadêmico [NutriFácil](https://github.com/LucasMKS/NutriFacil-A3), feita com Next.js 15 e TypeScript.

As telas de IMC, taxa metabólica basal e consumo de água reaproveitam dados preenchidos no navegador. Na tela de dieta, dá para selecionar alimentos por grupo e pedir sugestões de receitas.

## Rodar localmente

Use Node.js 22 e npm.

```sh
git clone https://github.com/LucasMKS/NutriFacil-Web.git
cd NutriFacil-Web
npm ci
npm run dev
```

Abra [localhost:3000](http://localhost:3000). A interface usa por padrão a API hospedada no Railway. Para testar tudo localmente, inicie a [API em Java](https://github.com/LucasMKS/NutriFacil-A3#rodar-e-testar) e altere a constante em [src/lib/api.tsx](src/lib/api.tsx).

```ts
const API_URL = "http://localhost:8080/api";
```

Mantenha o front-end em `http://localhost:3000`. Essa é a origem local aceita pela [configuração de CORS da API](https://github.com/LucasMKS/NutriFacil-A3/blob/main/src/main/java/com/gqs/nutrifacil/config/CorsConfig.java).

## Um fluxo para conferir

1. Em [IMC](http://localhost:3000/imc), use dados fictícios, por exemplo 70 kg e 1,75 m, e calcule o resultado.
2. Abra [TMB](http://localhost:3000/tmb). O peso e a altura já devem aparecer preenchidos.
3. Informe a idade e o sexo e faça o segundo cálculo. Na [tela de TMB](src/app/tmb/page.tsx), a altura é convertida de metros para centímetros antes do envio.

Os [dados salvos](src/lib/storage.ts) ficam no `localStorage` do navegador. Para recomeçar em um computador compartilhado, limpe os dados do site ou use uma janela privada.

A tela de [dieta](src/app/dieta/page.tsx) separa a consulta de alimentos da geração de receitas. Só a segunda parte depende de uma chave da Perplexity, configurada no back-end.

Para verificar a compilação, rode `npm run build`.
