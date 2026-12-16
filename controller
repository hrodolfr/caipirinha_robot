from pybricks.hubs import PrimeHub
from pybricks.pupdevices import Motor
from pybricks.parameters import Port, Direction
from pybricks.robotics import DriveBase
from pybricks.tools import wait
from usys import stdin
from uselect import poll

# Inicializa o Hub
hub = PrimeHub()

# Motores de locomoção: B (esquerdo) e F (direito)
motor_esquerdo = Motor(Port.B, Direction.CLOCKWISE)
motor_direito = Motor(Port.F, Direction.COUNTERCLOCKWISE)

# Motores auxiliares: Estrutura (A), Garra (C), Mecanismo extra (D) e Braço (E)
motor_estrutura = Motor(Port.A)
motor_garra = Motor(Port.C)
motor_extra = Motor(Port.D)
motor_braco = Motor(Port.E)

# Cria a base de direção
robo = DriveBase(motor_esquerdo, motor_direito, wheel_diameter=56, axle_track=112)

# Configura a leitura do teclado
teclado = poll()
teclado.register(stdin)

# Velocidades e potências (em %)
velocidade_frente = 200
velocidade_curva = 150

forca_estrutura = 70      # Potência da estrutura geral (Porta A)
forca_garra = 40          # Potência da garra (Porta C)
forca_subir_extra = 60    # Potência para subir no Ç (Porta D)
forca_descer_extra = 40   # Potência para descer no L (Porta D)
forca_subir_braco = 75    # Potência para subir o braço no 9 (Porta E)
forca_descer_braco = 55   # Potência aumentada de 35% para 55% para descer no 0 (Porta E)

# Variáveis para monitorar os motores auxiliares ativos
estrutura_ativa = False
garra_ativa = False
extra_ativa = False
braco_ativo = False

print("Todos os 6 motores configurados!")
print("W/A/S/D: Mover | [/]: Estrutura (A) | O/P: Garra (C) | L/Ç: Porta D | 9/0: Braco (E)")
print("ESPACO: Parar TUDO | Q: Sair")

while True:
    # 1. Verifica o teclado a todo momento
    if teclado.poll(10):
        tecla = stdin.read(1).lower()

        # Locomoção (Portas B e F)
        if tecla == "w":
            robo.drive(velocidade_frente, 0)
        elif tecla == "s":
            robo.drive(-velocidade_frente, 0)
        elif tecla == "a":
            robo.drive(0, -velocidade_curva)
        elif tecla == "d":
            robo.drive(0, velocidade_curva)

        # Estrutura completa (Porta A)
        elif tecla == "[":
            motor_estrutura.dc(forca_estrutura)   # Sentido horário
            estrutura_ativa = True
            wait(150)
        elif tecla == "]":
            motor_estrutura.dc(-forca_estrutura)  # Sentido anti-horário
            estrutura_ativa = True
            wait(150)

        # Garra (Porta C)
        elif tecla == "o":
            motor_garra.dc(forca_garra)
            garra_ativa = True
            wait(150)
        elif tecla == "p":
            motor_garra.dc(-forca_garra)
            garra_ativa = True
            wait(150)

        # Mecanismo extra (Porta D)
        elif tecla == "l":
            motor_extra.dc(-forca_descer_extra)  # Sentido anti-horário (descer)
            extra_ativa = True
            wait(150)
        elif tecla == "ç":
            motor_extra.dc(forca_subir_extra)    # Sentido horário (subir)
            extra_ativa = True
            wait(150)

        # Braço Pivotante (Porta E)
        elif tecla == "9":
            motor_braco.dc(forca_subir_braco)
            braco_ativo = True
            wait(150)
        elif tecla == "0":
            motor_braco.dc(-forca_descer_braco)
            braco_ativo = True
            wait(150)

        # FREIO GERAL: Para todos os 6 motores imediatamente
        elif tecla == " ":
            robo.stop()
            motor_estrutura.hold()
            motor_garra.hold()
            motor_extra.hold()
            motor_braco.hold()
            estrutura_ativa = False
            garra_ativa = False
            extra_ativo = False
            braco_ativo = False

        # Encerrar programa
        elif tecla == "q":
            robo.stop()
            motor_estrutura.stop()
            motor_garra.stop()
            motor_extra.stop()
            motor_braco.stop()
            print("Programa encerrado.")
            break

    # 2. Proteção automática de fim de curso em segundo plano
    if estrutura_ativa and motor_estrutura.stalled():
        motor_estrutura.hold()
        estrutura_ativa = False

    if garra_ativa and motor_garra.stalled():
        motor_garra.hold()
        garra_ativa = False

    if extra_ativa and motor_extra.stalled():
        motor_extra.hold()
        extra_ativa = False

    if braco_ativo and motor_braco.stalled():
        motor_braco.hold()
        braco_ativo = False

    wait(10)
