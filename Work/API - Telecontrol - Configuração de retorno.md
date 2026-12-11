
## Corpo que deve ser enviado para telecontrol
```
curl --location 'https://api2.telecontrol.com.br/posvenda-faturamento/faturamentos' \
--header 'Content-Type: application/json' \
--header 'access-application-key: 90b876e0ac790fc47258cbb9132beb444495460c' \
--header 'access-env: PRODUCTION' \
--data '{
    "posto": "01978180000143",
    "notaFiscal": "59287",
    "serie": "1",
    "emissao": "2026-09-16",
    "totalNota": "472.410000",
    "totalIpi": "28.230000",
    "totalIcms": "17.760000",
    "cfop": "6102",
    "transportadora": "",
    "valorFrete": "0.00",
    "envio": "",
    "codigoRastreio": "",
    "itens": [
        {
            "pedido": "83176535",
            "pedidoItem": "160809624",
            "peca": "AA001C00030",
            "quantidade": "10.000000",
            "preco": "20.960000",
            "baseIcms": "209.600000",
            "valorIcms": "8.380000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "209.600000",
            "valorIpi": "13.620000",
            "aliquotaIpi": "6.500000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "AA001C00030"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809626",
            "peca": "AA021C00179",
            "quantidade": "3.000000",
            "preco": "15.860000",
            "baseIcms": "47.580000",
            "valorIcms": "1.900000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "47.580000",
            "valorIpi": "3.090000",
            "aliquotaIpi": "6.500000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "AA021C00179"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809625",
            "peca": "DD00008314",
            "quantidade": "10.000000",
            "preco": "11.170000",
            "baseIcms": "111.700000",
            "valorIcms": "4.470000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "111.700000",
            "valorIpi": "7.260000",
            "aliquotaIpi": "6.500000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "DD00008314"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809620",
            "peca": "A1010608000",
            "quantidade": "3.000000",
            "preco": "4.400000",
            "baseIcms": "13.200000",
            "valorIcms": "0.530000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "13.200000",
            "valorIpi": "1.030000",
            "aliquotaIpi": "7.800000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "A1010608000"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809621",
            "peca": "AA004R00112",
            "quantidade": "1.000000",
            "preco": "62.100000",
            "baseIcms": "62.100000",
            "valorIcms": "2.480000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "62.100000",
            "valorIpi": "3.230000",
            "aliquotaIpi": "5.200000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "AA004R00112"
        }
    ]
}'
```

# Parte 1: Primeiros dados

```
"posto": "01978180000143",
    "notaFiscal": "59287",
    "serie": "1",
    "emissao": "2026-09-16",
    "totalNota": "472.410000",
    "totalIpi": "28.230000",
    "totalIcms": "17.760000",
    "cfop": "6102",
    "transportadora": "",
    "valorFrete": "0.00",
    "envio": "",
    "codigoRastreio": "",
```

Todas as informações podem ser obtidas dentro da SF2010

# Parte 2: criação dos itens
```
"itens": [
        {
            "pedido": "83176535",
            "pedidoItem": "160809624",
            "peca": "AA001C00030",
            "quantidade": "10.000000",
            "preco": "20.960000",
            "baseIcms": "209.600000",
            "valorIcms": "8.380000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "209.600000",
            "valorIpi": "13.620000",
            "aliquotaIpi": "6.500000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "AA001C00030"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809626",
            "peca": "AA021C00179",
            "quantidade": "3.000000",
            "preco": "15.860000",
            "baseIcms": "47.580000",
            "valorIcms": "1.900000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "47.580000",
            "valorIpi": "3.090000",
            "aliquotaIpi": "6.500000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "AA021C00179"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809625",
            "peca": "DD00008314",
            "quantidade": "10.000000",
            "preco": "11.170000",
            "baseIcms": "111.700000",
            "valorIcms": "4.470000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "111.700000",
            "valorIpi": "7.260000",
            "aliquotaIpi": "6.500000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "DD00008314"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809620",
            "peca": "A1010608000",
            "quantidade": "3.000000",
            "preco": "4.400000",
            "baseIcms": "13.200000",
            "valorIcms": "0.530000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "13.200000",
            "valorIpi": "1.030000",
            "aliquotaIpi": "7.800000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "A1010608000"
        },
        {
            "pedido": "83176535",
            "pedidoItem": "160809621",
            "peca": "AA004R00112",
            "quantidade": "1.000000",
            "preco": "62.100000",
            "baseIcms": "62.100000",
            "valorIcms": "2.480000",
            "aliquotaIcms": "4.000000",
            "baseIpi": "62.100000",
            "valorIpi": "3.230000",
            "aliquotaIpi": "5.200000",
            "baseSubsTributaria": "0.00",
            "valorSubsTributaria": "0.00",
            "pecaPedida": "AA004R00112"
        }
    ]
```

Todos os itens podem ser encontrados na SD2010 com exceção de "pedidoItem" e "pedido" pois "pedidoItem" é o id de item de pedido que fica dentro da telecontrol e "pedido" é o id do pedido da telecontrol que sempre vai ser o C5_PEDCLI (porem sem os 2 caracteres iniciais já que no protheus os pedidos vem sempre com ou PV ou OS quando vem da telecontrol)
# Query com a nota escolhida para replicação
```
SELECT C5_NOTA,C5_PEDCLI, * FROM SC5010 
WHERE 
C5_VEND1 = '1379' 
AND C5_EMISSAO LIKE '2026%'
AND C5_TIPO = 'N'
AND C5_PEDCLI LIKE 'PV%'
AND C5_NUM = '579392'
      
SELECT * FROM SF2010 WHERE 
F2_DOC = '000261035' 
AND F2_EMISSAO LIKE '2026%'

SELECT * FROM SD2010 WHERE 
D2_DOC = '000261035' 
AND D2_EMISSAO LIKE '2026%'
```

# Criacao do teste: criação do pedido
![[Pasted image 20261208172813.png]]

# Simulando query: trazendo informações

Parte feita para simular um pedido que deve ser retornado para a telecontrol, usaremos essa query abaixo trazendo todos os campos necessários.. 

```

```

# Código:


MV_ROSENV - nome da env
MV_ROSKEY - chave de segurança
MV_ROSAPI - link de faturamento

* Função teste de conexão com a API

* Select do banco


