# Gdpr
import hashlib

class DadosPessoais:
    def __init__(self, nome, email, endereco):
        self.nome = nome
        self.email = email
        self.endereco = endereco

    def obter_consentimento(self):
        # Implemente a lógica para obter o consentimento do titular
        return True

    def tratar_dados(self):
        # Implemente a lógica para tratar os dados
        print("Tratando dados...")

    def armazenar_dados(self):
        # Implemente a lógica para armazenar os dados
        print("Armazenando dados...")

class ControladorDeDados:
    def __init__(self):
        self.dados_pessoais = []

    def adicionar_dados(self, dados_pessoais):
        self.dados_pessoais.append(dados_pessoais)

    def obter_dados(self, email):
        for dados in self.dados_pessoais:
            if dados.email == email:
                return dados
        return None

    def atualizar_dados(self, email, novos_dados):
        dados = self.obter_dados(email)
        if dados:
            dados.nome = novos_dados.nome
            dados.email = novos_dados.email
            dados.endereco = novos_dados.endereco

    def excluir_dados(self, email):
        dados = self.obter_dados(email)
        if dados:
            self.dados_pessoais.remove(dados)

# Creat um objeto ControladorDeDados
controlador = ControladorDeDados()

# Creat um objeto DadosPessoais
dados_pessoais = DadosPessoais("João", "joao@example.com", "Rua 123")

# Obtenha o consentimento do titular
consentimento = dados_pessoais.obter_consentimento()

# Trate os dados
dados_pessoais.tratar_dados()

# Armazene os dados
controlador.adicionar_dados(dados_pessoais)
dados_pessoais.armazenar_dados()
