
Posicione aqui os arquivos e pastas de código-fonte do projeto. A cada entrega de sprint, será considerado o último commit dentro do prazo. A partir dali, toda e qualquer alteração será considerada na próxima sprint. Apague este arquivo .md ao final do módulo.

algoritmo "Campeonato UniItalo"
var
   j: vetor[1..12] de caractere
   c: vetor[1..12] de caractere
   t: vetor[1..12] de real
   r: vetor[1..12] de inteiro

   equipe: vetor[1..3] de caractere
   total: vetor[1..3] de real

   campeonato: caractere
   i, k: inteiro
   opcao: inteiro
   cadastrado: logico
   corridaFeita: logico

   tabela, ptsJog, eqR: vetor[1..12] de inteiro
   nomeR, carroR: vetor[1..12] de caractere
   tempoR: vetor[1..12] de real
   eqNomeR: vetor[1..3] de caractere
   tmpEq: vetor[1..3] de real
   ptsEq: vetor[1..3] de inteiro
   auxT: real
   auxN, auxC: caractere
   auxE, auxP, p, eq: inteiro

   qtdTec, qtdPCGamer, qtdPCAdm, qtdServ, qtdSw, qtdRot, qtdAP, qtdMon: inteiro
   cabosFinais, cabosTronco, metros, dias: inteiro
   precoPCGamer, precoPCAdm, precoMon, precoServ, precoSw, precoRot, precoAP: real
   precoMetro, valorHora: real
   custoPCGamer, custoPCAdm, custoMon, custoServ, custoSw, custoRot, custoAP: real
   custoCabo, custoMO, custoTotal, horas, horasTec: real

inicio
   cadastrado <- falso
   corridaFeita <- falso
   opcao <- 0

   enquanto opcao <> 7 faca
      escreval("========================================")
      escreval("   === CAMPEONATO DE CORRIDA ===")
      escreval("========================================")
      escreval("1. In�cio da competi��o")
      escreval("2. Cadastro de Equipes")
      escreval("3. Relat�rio da ultima corrida")
      escreval("4. Classifica��o e ranking")
      escreval("5. Relat�rio de participantes")
      escreval("6. Relat�rio da infraestrutura")
      escreval("7. Sair")
      escreva("Escolha uma op��o: ")
      leia(opcao)
      escreval("")

      escolha opcao
         caso 1
            se cadastrado = falso entao
               escreval("n�o h� equipes cadastradas")
               escreval("")
            senao
               escreval("=== IN�CIO DA COMPETI��O ===")
               para i de 1 ate 12 faca
                  escreva("Tempo de ", j[i], " (", c[i], ") em segundos: ")
                  leia(t[i])
               fimpara

               // posicoes
               para i de 1 ate 12 faca
                  r[i] <- 1
               fimpara

               // C�lculo de posi��es
               para i de 1 ate 12 faca
                  para k de 1 ate 12 faca
                     se t[i] > t[k] entao
                        r[i] <- r[i] + 1
                     fimse
                  fimpara
               fimpara

               // Calculo das equipes
               total[1] <- t[1] + t[2] + t[3] + t[4]
               total[2] <- t[5] + t[6] + t[7] + t[8]
               total[3] <- t[9] + t[10] + t[11] + t[12]

               corridaFeita <- verdadeiro
               escreval("")
               escreval("Resultados prontos")
               escreval("")
            fimse

         caso 2
            escreval("=== GERENCIAMENTO DO CAMPEONATO ===")
            escreva("Nome do campeonato: ")
            leia(campeonato)
            escreval("")

            escreval("-CADASTRO DAS EQUIPES-")
            para i de 1 ate 3 faca
               escreva("Nome da equipe ", i, ": ")
               leia(equipe[i])
            fimpara

            escreval("")
            escreval("-Cadastro dos Participantes-")
            escreval("Participantes  na seguinte ordem: n�mero 1 ao 4 = ", equipe[1], " 5 ao 8 = ", equipe[2], " 9 a 12 = ", equipe[3])
            para i de 1 ate 12 faca
               escreva("Nome do participante ", i, ": ")
               leia(j[i])
               escreva("Modelo do carro do(a) ", j[i], ": ")
               leia(c[i])
            fimpara

            cadastrado <- verdadeiro
            corridaFeita <- falso
            escreval("")
            escreval("Participantes cadastrados.")
            escreval("")

         caso 3
            se cadastrado = falso entao
               escreval("n�o h� participantes o suficiente.")
               escreval("")
            senao
               escreval("========================================")
               escreval("CAMPEONATO:", campeonato)
               escreval("========================================")

               escreval("--FORMA��O DAS EQUIPES--")
               escreval("EQUIPE 1 (", equipe[1], "): ", j[1], ", ", j[2], ", ", j[3], " e ", j[4])
               escreval("EQUIPE 2 (", equipe[2], "): ", j[5], ", ", j[6], ", ", j[7], " e ", j[8])
               escreval("EQUIPE 3 (", equipe[3], "): ", j[9], ", ", j[10], ", ", j[11], " e ", j[12])
               escreval("")

               escreval("--RESULTADO INDIVIDUAL--")
               para i de 1 ate 12 faca
                  escreval(j[i], " - Posicao: ", r[i], "� - Tempo: ", t[i], "s")
               fimpara
               escreval("")

               escreval("=== RESULTADO DAS EQUIPES ===")
               para i de 1 ate 3 faca
                  escreval(equipe[i], " - Tempo total: ", total[i], "s")
               fimpara
               escreval("")

               // Resultado
               se (total[1] <= total[2]) e (total[1] <= total[3]) entao
                  escreval("Equipe vitoriosa: ", equipe[1])
               senao
                  se (total[2] <= total[1]) e (total[2] <= total[3]) entao
                     escreval("Equipe vitoriosa: ", equipe[2])
                  senao
                     escreval("Equipe vitoriosa: ", equipe[3])
                  fimse
               fimse
               escreval("========================================")
               escreval("")
            fimse

         caso 4
            se corridaFeita = falso entao
               escreval("Nenhuma corrida realizada. Use a op��o 1 primeiro.")
               escreval("")
            senao
               // Tabela de pontos por posi��o (1� ao 12� lugar)
               tabela[1] <- 25
               tabela[2] <- 18
               tabela[3] <- 15
               tabela[4] <- 12
               tabela[5] <- 10
               tabela[6] <- 8
               tabela[7] <- 6
               tabela[8] <- 4
               tabela[9] <- 2
               tabela[10] <- 1
               tabela[11] <- 0
               tabela[12] <- 0

               // CALCULAR CLASSIFICA��O (pontos por jogador e por equipe)
               para i de 1 ate 3 faca
                  ptsEq[i] <- 0
                  tmpEq[i] <- total[i]
                  eqNomeR[i] <- equipe[i]
               fimpara

               para i de 1 ate 12 faca
                  p <- r[i]
                  ptsJog[i] <- tabela[p]
                  eq <- (i - 1) \ 4 + 1
                  ptsEq[eq] <- ptsEq[eq] + ptsJog[i]
               fimpara

               // RANKING AUTOM�TICO DOS JOGADORES (ordena��o por tempo)
               // Trabalha em c�pias, para n�o alterar os dados originais
               para i de 1 ate 12 faca
                  nomeR[i] <- j[i]
                  carroR[i] <- c[i]
                  tempoR[i] <- t[i]
                  eqR[i] <- (i - 1) \ 4 + 1
               fimpara

               para i de 1 ate 11 faca
                  para k de 1 ate 12 - i faca
                     se tempoR[k] > tempoR[k + 1] entao
                        auxT <- tempoR[k]
                        tempoR[k] <- tempoR[k + 1]
                        tempoR[k + 1] <- auxT

                        auxN <- nomeR[k]
                        nomeR[k] <- nomeR[k + 1]
                        nomeR[k + 1] <- auxN

                        auxC <- carroR[k]
                        carroR[k] <- carroR[k + 1]
                        carroR[k + 1] <- auxC

                        auxE <- eqR[k]
                        eqR[k] <- eqR[k + 1]
                        eqR[k + 1] <- auxE
                     fimse
                  fimpara
               fimpara

               escreval("========================================")
               escreval("=== RANKING GERAL DOS JOGADORES ===")
               escreval("Campeonato: ", campeonato)
               escreval("========================================")
               para p de 1 ate 12 faca
                  eq <- eqR[p]
                  escreval(p, "� - ", nomeR[p], " (", equipe[eq], ") - Carro: ", carroR[p], " - Tempo: ", tempoR[p]:0:2, " s - Pontos: ", tabela[p])
               fimpara
               escreval("")

               // RANKING AUTOM�TICO DAS EQUIPES
               // (mais pontos primeiro; empate = menor tempo total)
               para i de 1 ate 2 faca
                  para k de 1 ate 3 - i faca
                     se (ptsEq[k] < ptsEq[k + 1]) ou ((ptsEq[k] = ptsEq[k + 1]) e (tmpEq[k] > tmpEq[k + 1])) entao
                        auxP <- ptsEq[k]
                        ptsEq[k] <- ptsEq[k + 1]
                        ptsEq[k + 1] <- auxP

                        auxT <- tmpEq[k]
                        tmpEq[k] <- tmpEq[k + 1]
                        tmpEq[k + 1] <- auxT

                        auxN <- eqNomeR[k]
                        eqNomeR[k] <- eqNomeR[k + 1]
                        eqNomeR[k + 1] <- auxN
                     fimse
                  fimpara
               fimpara

               escreval("=== RANKING DAS EQUIPES ===")
               para p de 1 ate 3 faca
                  escreval(p, "� - ", eqNomeR[p], " - Pontos: ", ptsEq[p], " - Tempo total: ", tmpEq[p]:0:2, " s")
               fimpara
               escreval("")
               escreval("Equipe campe� (por pontos): ", eqNomeR[1])
               escreval("Piloto campe�o: ", nomeR[1])
               escreval("========================================")
               escreval("")
            fimse

         caso 5
            se cadastrado = falso entao
               escreval("N�o h� participantes cadastrados. Use a op��o 2.")
               escreval("")
            senao
               escreval("========================================")
               escreval("=== RELAT�RIO DE PARTICIPANTES ===")
               escreval("Campeonato: ", campeonato)
               escreval("Total de equipes: 3")
               escreval("Total de participantes: 12")
               escreval("========================================")
               para i de 1 ate 12 faca
                  eq <- (i - 1) \ 4 + 1
                  escreval("Participante ", i, ": ", j[i])
                  escreval("   Carro: ", c[i])
                  escreval("   Equipe: ", equipe[eq])
                  se corridaFeita = verdadeiro entao
                     escreval("   Tempo: ", t[i]:0:2, " s - Posi��o: ", r[i], "�")
                  senao
                     escreval("   Ainda n�o disputou a corrida")
                  fimse
               fimpara
               escreval("")
            fimse

         caso 6
            escreval("========================================")
            escreval("=== SIMULADOR DE INFRAESTRUTURA DA ARENA ===")
            escreval("Baseado na topologia (Sala de Servidores e Sala da Competi��o)")
            escreval("========================================")

            escreva("Quantidade de t�cnicos na implanta��o (m�nimo 1): ")
            leia(qtdTec)
            enquanto qtdTec < 1 faca
               escreva("Valor inv�lido. Informe no m�nimo 1: ")
               leia(qtdTec)
            fimenquanto

            // Quantidades conforme a topologia do Packet Tracer
            qtdPCGamer <- 12
            qtdPCAdm <- 2
            qtdServ <- 3
            qtdSw <- 4
            qtdRot <- 1
            qtdAP <- 1
            qtdMon <- qtdPCGamer + qtdPCAdm

            // Pre�os estimados (ajuste conforme a pesquisa de mercado do grupo)
            precoPCGamer <- 7500
            precoPCAdm <- 3500
            precoMon <- 1400
            precoServ <- 12000
            precoSw <- 3000
            precoRot <- 2500
            precoAP <- 600
            precoMetro <- 4.5
            valorHora <- 60

            // Cabeamento: 1 cabo por equipamento final + links entre os equipamentos de rede
            cabosFinais <- qtdPCGamer + qtdPCAdm + qtdServ + qtdAP
            cabosTronco <- 4
            metros <- cabosFinais * 10 + cabosTronco * 30

            // Custos
            custoPCGamer <- qtdPCGamer * precoPCGamer
            custoPCAdm <- qtdPCAdm * precoPCAdm
            custoMon <- qtdMon * precoMon
            custoServ <- qtdServ * precoServ
            custoSw <- qtdSw * precoSw
            custoRot <- qtdRot * precoRot
            custoAP <- qtdAP * precoAP
            custoCabo <- metros * precoMetro

            // M�o de obra e tempo de implanta��o
            horas <- qtdPCGamer * 2 + qtdPCAdm * 1.5 + qtdServ * 3 + qtdSw * 3 + qtdRot * 4 + qtdAP + metros / 20
            custoMO <- horas * valorHora
            horasTec <- horas / qtdTec
            dias <- int(horasTec / 8)
            se dias * 8 < horasTec entao
               dias <- dias + 1
            fimse

            custoTotal <- custoPCGamer + custoPCAdm + custoMon + custoServ + custoSw + custoRot + custoAP + custoCabo + custoMO

            escreval("")
            escreval("=== RELAT�RIO DA INFRAESTRUTURA NECESS�RIA ===")
            escreval("Computadores gamers:  ", qtdPCGamer, " x R$ ", precoPCGamer:0:2, " = R$ ", custoPCGamer:0:2)
            escreval("Computadores ADM:     ", qtdPCAdm, " x R$ ", precoPCAdm:0:2, " = R$ ", custoPCAdm:0:2)
            escreval("Monitores:            ", qtdMon, " x R$ ", precoMon:0:2, " = R$ ", custoMon:0:2)
            escreval("Servidores:           ", qtdServ, " x R$ ", precoServ:0:2, " = R$ ", custoServ:0:2)
            escreval("Switches:             ", qtdSw, " x R$ ", precoSw:0:2, " = R$ ", custoSw:0:2)
            escreval("Roteadores:           ", qtdRot, " x R$ ", precoRot:0:2, " = R$ ", custoRot:0:2)
            escreval("Access Point:         ", qtdAP, " x R$ ", precoAP:0:2, " = R$ ", custoAP:0:2)
            escreval("Cabeamento:           ", metros, " m x R$ ", precoMetro:0:2, " = R$ ", custoCabo:0:2)
            escreval("M�o de obra:          ", horas:0:1, " h x R$ ", valorHora:0:2, " = R$ ", custoMO:0:2)
            escreval("")
            escreval("T�cnicos na equipe: ", qtdTec)
            escreval("Tempo de implanta��o: ", dias, " dia(s) �til(eis) de 8 h")
            escreval("CUSTO TOTAL ESTIMADO: R$ ", custoTotal:0:2)
            escreval("========================================")
            escreval("")

         caso 7
            escreval("Encerrando programa")

         outrocaso
            escreval("Op��o inv�lida.")
            escreval("")
      fimescolha
   fimenquanto

fimalgoritmo


