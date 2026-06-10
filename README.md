[Consulta Cnpj API](https://apify.com/brasil-scrapers/consulta-cnpj-api?fpr=data)

# Consulta CNPJ Scraper for Apify (Search CNPJ brazilian companies)

# How it Works

Fast and reliable web scraping tool to extract data from the Receita Federal website. Extracts data from brazilian companies
given it's CNPJ code.
It retrieves the following types of data:

- Registration informations
- Contact informations: only phone numbers
- Address
- Partners: includes the name and the role of partner
- CNAEs: those are codes like merchant category codes (MCCs) but are brazilian specific. It also contains the description and if it's the primary code of that company.

# Input Options

The only required input is an array of cnpjs.

## cnpjs

Array of cnpjs, only numbers are accepted.

# Sample Data

```
{	
	"registrationInformations": {
		"cnpj": "10338320000100",
		"Razão Social": "Afluente Transmissao de Energia Eletrica S.a.",
		"Data da Abertura": "08/09/2008",
		"Porte": "Sem Enquadramento",
		"Natureza Jurídica": "Sociedade Anônima Aberta",
		"Opção pelo MEI": "Não",
		"Opção pelo Simples": "Não",
		"Capital Social": "R$ 63.084.700,00",
		"Tipo": "Matriz",
		"Situação": "Ativa",
		"Data Situação Cadastral": "08/09/2008"
	},
	"contactInformations": {
		"phoneNumbers": [
			"(21) 2253-5252",
			"(21) 2253-4242"
		]
	},
	"address": {
		"Logradouro": "Praia Do Flamengo, 78",
		"Complemento": "1 Andar (Parte)",
		"Bairro": "Flamengo",
		"CEP": "22210-030",
		"Município": "Rio de Janeiro",
		"Estado": "Rio de Janeiro"
	},
	"cnaes": [
		{
			"code": "6462-0-00",
			"description": "holdings de instituicoes nao financeiras",
			"isPrimary": true
		},
		{
			"code": "3512-3-00",
			"description": "transmissao de energia eletrica",
			"isPrimary": false
		}
	],
	"partners": [
		{
			"name": "Fabiano da Rosa Carvalho",
			"role": "Diretor"
		},
		{
			"name": "Fabiano Uchoas Ribeiro",
			"role": "Diretor"
		},
		{
			"name": "Fabio Dias Folchetti",
			"role": "Diretor"
		},
		{
			"name": "Juliano Pansanato de Souza",
			"role": "Conselheiro de Administra&#xe7;&#xe3;o"
		},
		{
			"name": "Luciana Maximino Maia",
			"role": "Diretor"
		},
		{
			"name": "Renato de Almeida Rocha",
			"role": "Diretor"
		}
	]
}
```