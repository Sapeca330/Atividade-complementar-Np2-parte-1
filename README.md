# Atividade-complementar-Np2-parte-1

print("=" * 60)
print("--- BEM-VINDO AO SISTEMA DE CONTROLE DE NOTAS ---".center(60))
print("=" * 60)

def Contagem_Alunos():
while True:
try:
Alunos = []
Professor = input("INSIRA O NOME DO PROFESSOR: ")
Disciplina = input("INSIRA O NOME DA DISCIPLINA: ")
Numero_Aluno = int(input("INSIRA A QUANTIDADE DE ALUNOS A SEREM MATRICULADOS: "))

  for I in range(Numero_Aluno):
  print(f"\nCADASTRO DO {I + 1}º ALUNO")

 Nome_Aluno = input("NOME DO ALUNO: ")
 Nota_P1 = float(input("NOTA DA P1: "))
 Nota_P2 = float(input("NOTA DA P2: "))
 Media = (Nota_P1 + Nota_P2) / 2
 if Media >= 6:
  Situacao = "APROVADO" 
  else:
   print("REPROVADO")

 Dados_Aluno = [Nome_Aluno, Nota_P1, Nota_P2, Media, Situacao]
            Alunos.append(Dados_Aluno)
            while True:
            print("=" * 60)
print(f"---ESCOLHA UMA DAS OPÇÕES ABAIXO:---".center(60))
    print("=" * 60)
   print("1.GERAR RELATÓRIO COMPLETO".center(60))
  print("2.INICIAR NOVO CADASTRO   ".center(60))
  print("3.SAIR DO SISTEMA         ".center(60))
    print("-" * 60)
            try:
            Opcao_Professor = int(input("INSIRA O NÚMERO DA SUA OPÇÃO: "))
  if Opcao_Professor == 1:
 print("---RELATÓRIO GERADO-- ".center(80))
    print("=" * 60)
    print(f"PROFESSOR: {Professor}")
    print(f"DISCIPLINA: {Disciplina}")
    print(f"ALUNOS MATRICULADOS: {Numero_Aluno}")
    print("-" * 60)
for Aluno in Alunos:
    Nome = Aluno[0]
    P1 = Aluno[1]
    P2 = Aluno[2]
    Medias = Aluno[3]
    Resultado = Aluno[4]
    print(f"{Nome:10} NP1: {P1:.1f} NP2: {P2:.1f} Média: {Medias:.1f} Situação: {Resultado}")
    print("-" * 60)
    continue
    elif Opcao_Professor == 2:
      return Contagem_Alunos()
    else: 
      print("=" * 60)
      print("---SISTEMA ENCERRADO--".center(80))
      print("=" * 60)
      return    """encerra o programa"""
              

 except ValueError:
                print("---INSIRA UM NÚMERO VÁLIDO---")
    except ValueError:
        print("---INSIRA OS DADOS CORRETOS---")
        
if **name** == "**main**":
Contagem_Alunos()
