# atividade-9
algoritmo "calculadoraimposto"
var
   valor_dolar, valor_final: real
   inicio
      escreva("Valor do produto em dólares: U$ ")
         leia(valor_dolar)

            se (valor_dolar > 50) entao
                  // Aplica 60% de taxa
                        valor_final <- valor_dolar * 1.60
                           senao
                                 // Caso contrário, aplica-se apenas o valor original (ou conforme regra local)
                                       valor_final <- valor_dolar
                                          fimse

                                             escreval("Valor total com impostos: U$ ", valor_final:5:2)
                                             fimalgoritmo
                                             