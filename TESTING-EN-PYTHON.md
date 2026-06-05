## estructura del proyecto

```cli
├── Dockerfile
├── README.md
├── prubas
├── pyproject.toml
├── scripts
├── src
│   └── domain
│       ├── model
│       │   ├── E_PRESTAMO.py
│       │   ├── E_TIPO_PRESTAMO.py
│       │   └── Q_PERSONA.py
│       └── service
│           └── Q_EVALUAR.py
└── tests
    ├── domain
    └── test_q_persona.py
```

## CONTEXTO

se realizo una pequeña poc en donde la idea es simular un pequeño sistema bancario en donde devuelva el tipo de credito que tiene la persona y si el credito es concedido o no.


##TDD

### GREEN
lo primero que se realiza es una pequeña prueba en donde se verifica si la persona tiene el credito aprovado o no

``` python
from domain.model.Q_PERSONA import Q_PERSONA
from domain.model.E_PRESTAMO import E_PRESTAMO

class Q_EVALUAR(Q_PERSONA):
    def __init__(V_EVALUAR, name, age, alive, occupation, V_PUNTAJE_C):
        super().__init__(name, age, alive, occupation, V_PUNTAJE_C)
    
    def F_EVALUAR(self):
        if self.V_PUNTAJE_C >= 70 and self.alive:
            return E_PRESTAMO.APROBADO
        else:
            return E_PRESTAMO.RECHAZADO
```

[test_q_persona.py-test_credit_approv](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/86d5e8890cb22378eab5c2af46da347fdd479dfe/tests/test_q_persona.py#L12-L15)

<img alt="imagen" src="https://github.com/user-attachments/assets/db75d548-04f8-42d5-80d3-f8707cbacc66" />

### RED

se realiza la logica que al momento de estar incompleta va a fallar para poder realizar una refactorizacion del codigo

se realizo la siguiente modificacion en el codigo

[Q_EVALUAR_F_EVALUAR_TIPO_PRESTAMO](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/0482a4679da6d1d409e2759d32f944ed4227336c/src/domain/service/Q_EVALUAR.py#L14-L17)

para el anterior cambio se realizo las siguientes pruebas

[test_q_person-test_loan_tipe](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/0482a4679da6d1d409e2759d32f944ed4227336c/tests/test_q_persona.py#L17-L20)

y se tiene como resultado lo siguiente

<img alt="imagen" src="https://github.com/user-attachments/assets/fc9718eb-6586-42af-a199-c344a15b3d2b" />

### REFACTOR

se realiza la refactorizacion del codigo para que se pueda ejecutar la prueba anteriormente mostrada [Prueba](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/0482a4679da6d1d409e2759d32f944ed4227336c/tests/test_q_persona.py#L17-L20)

se realizo la siguiente refactorizacion del codigo

[Q_EVALUAR_F_EVALUAR_TIPO_PRESTAMO](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/b0809f81eab462390d788001cdaa3d1b8b8f2433/src/domain/service/Q_EVALUAR.py#L15-L21)

dando como resultado lo siguiente en el test

<img src="https://github.com/user-attachments/assets/64960228-2c20-4b68-8ec1-e0726746c18a" />

## PATRON AAA

Se realizo el cambio de las pruebas para que de esta manera pueda seguir el patron AAA  (ARRANGE, ACT, ASSERT)

[TEST CON FORMATO AAA](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/2b395188c344828bd4eb56df5230d5369b7200ae/tests/test_q_persona.py#L13-L33)

## PLANIFICACION DE PRUEBAS

se tienen en cuenta los siguientes casos del sistema

| Caso                                  | age | alive | V_PUNTAJE_C | Resultado esperado      |
| ------------------------------------- | --- | ----- | ----------- | ----------------------- |
| Aprobado, menor de edad (age=17)      | 17  | True  | 80          | `R_PRESTAMO_ESPECIAL`   |
| Aprobado, límite menor (age=18)       | 18  | True  | 80          | `R_PRESTAMO_DENEGADO`   |
| Aprobado, adulto sin rango (age=30)   | 30  | True  | 80          | `R_PRESTAMO_DENEGADO`   |
| Aprobado, límite regular (age=40)     | 40  | True  | 80          | `R_PRESTAMO_REGULAR`    |
| Aprobado, dentro rango regular (age=59) | 59 | True | 80          | `R_PRESTAMO_REGULAR`    |
| Aprobado, límite superior (age=60)    | 60  | True  | 80          | `R_PRESTAMO_DENEGADO`   |
| Rechazado, puntaje bajo               | 30  | True  | 60          | `R_PRESTAMO_DENEGADO`   |
| Persona muerta                        | 30  | False | 80          | `R_PRESTAMO_DENEGADO`   |

para tener en cuenta cada una de las puebas se realizaron los siguientes cambios en el archivo tests/test_q_persona.py


[tests_finales](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/6964face081492c1181b6b11f43f6bdd08ea719f/tests/test_q_persona.py#L37-L55)

<img width="2540" height="286" alt="imagen" src="https://github.com/user-attachments/assets/4f298630-5911-4166-b163-320af95ba944" />

#covertura

para poder agilizar las cosas se creo un archivo poml en donde estan las dependencias necesarias entre las que se encuentran coverage.py

entonces para correr el programa lo unico que toca hacer es crear la imagen y correr el contenedor

```cli
docker build -t mi_proyecto .
```

```cli
docker run mi_proyecto pytest
```
se tiene como resultado lo siguiente

<img alt="imagen" src="https://github.com/user-attachments/assets/d4aed155-d2d8-40b5-aa1d-0bd35323c359" />


tambien se crea un archivo html con la informacion que se guarda en htmlcov/class_index.html

<img alt="imagen" src="https://github.com/user-attachments/assets/7771430a-b4fa-45c4-8443-84cc53ae2169" />

