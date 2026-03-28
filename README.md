def criar_usuario(usuarios):
    cpf = input("Informe o CPF (somente números): ")

    usuario = filtrar_usuario(cpf, usuarios)

    if usuario:
        print("Já existe usuário com esse CPF.")
        return

    nome = input("Nome completo: ")
    data_nascimento = input("Data de nascimento (dd-mm-aaaa): ")
    endereco = input("Endereço: ")

    usuarios.append({
        "nome": nome,
        "cpf": cpf,
        "data_nascimento": data_nascimento,
        "endereco": endereco
    })

    print("Usuário criado com sucesso!")


def filtrar_usuario(cpf, usuarios):
    for usuario in usuarios:
        if usuario["cpf"] == cpf:
            return usuario
    return None


def criar_conta(agencia, numero_conta, usuarios):
    cpf = input("Informe o CPF do usuário: ")
    usuario = filtrar_usuario(cpf, usuarios)

    if usuario:
        print("Conta criada com sucesso!")
        return {
            "agencia": agencia,
            "numero_conta": numero_conta,
            "usuario": usuario,
            "saldo": 0,
            "extrato": "",
            "saques": 0
        }

    print("Usuário não encontrado.")


def listar_contas(contas):
    for conta in contas:
        print(f"""
Agência: {conta['agencia']}
Conta: {conta['numero_conta']}
Titular: {conta['usuario']['nome']}
""")


def depositar(conta):
    valor = float(input("Valor do depósito: "))
    
    if valor > 0:
        conta["saldo"] += valor
        conta["extrato"] += f"Depósito: R$ {valor:.2f}\n"
        print("Depósito realizado!")
    else:
        print("Valor inválido.")


def sacar(conta):
    valor = float(input("Valor do saque: "))
    LIMITE = 500
    LIMITE_SAQUES = 3

    if valor > conta["saldo"]:
        print("Saldo insuficiente.")
    elif valor > LIMITE:
        print("Limite por saque excedido.")
    elif conta["saques"] >= LIMITE_SAQUES:
        print("Limite de saques atingido.")
    elif valor > 0:
        conta["saldo"] -= valor
        conta["extrato"] += f"Saque: R$ {valor:.2f}\n"
        conta["saques"] += 1
        print("Saque realizado!")
    else:
        print("Valor inválido.")


def mostrar_extrato(conta):
    print("\n====== EXTRATO ======")
    print(conta["extrato"] if conta["extrato"] else "Sem movimentações.")
    print(f"\nSaldo: R$ {conta['saldo']:.2f}")
    print("=====================")


def selecionar_conta(contas):
    numero = int(input("Informe o número da conta: "))
    
    for conta in contas:
        if conta["numero_conta"] == numero:
            return conta
    
    print("Conta não encontrada.")
    return None


def menu():
    print("""
[nu] Novo usuário
[nc] Nova conta
[lc] Listar contas
[d] Depositar
[s] Sacar
[e] Extrato
[q] Sair
""")


def main():
    usuarios = []
    contas = []
    AGENCIA = "0001"

    while True:
        menu()
        opcao = input("Escolha: ")

        if opcao == "nu":
            criar_usuario(usuarios)

        elif opcao == "nc":
            numero_conta = len(contas) + 1
            conta = criar_conta(AGENCIA, numero_conta, usuarios)
            
            if conta:
                contas.append(conta)

        elif opcao == "lc":
            listar_contas(contas)

        elif opcao == "d":
            conta = selecionar_conta(contas)
            if conta:
                depositar(conta)

        elif opcao == "s":
            conta = selecionar_conta(contas)
            if conta:
                sacar(conta)

        elif opcao == "e":
            conta = selecionar_conta(contas)
            if conta:
                mostrar_extrato(conta)

        elif opcao == "q":
            print("Saindo...")
            break

        else:
            print("Opção inválida.")


if __name__ == "__main__":
    main()
