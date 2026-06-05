## estructura del proyecto

```cli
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

### REED

se realiza la logica que al momento de estar incompleta va a fallar para poder realizar una refactorizacion del codigo

se realizo la siguiente modificacion en el codigo

[Q_EVALUAR_F_EVALUAR_TIPO_PRESTAMO](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/0482a4679da6d1d409e2759d32f944ed4227336c/src/domain/service/Q_EVALUAR.py#L14-L17)

para el anterior cambio se realizo las siguientes pruebas

[test_q_person-test_loan_tipe](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/0482a4679da6d1d409e2759d32f944ed4227336c/tests/test_q_persona.py#L17-L20)

y se tiene como resultado lo siguiente

<img alt="imagen" src="https://github.com/user-attachments/assets/fc9718eb-6586-42af-a199-c344a15b3d2b" />

## REFACTOR

se realiza la refactorizacion del codigo para que se pueda ejecutar la prueba anteriormente mostrada [Prueba](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/0482a4679da6d1d409e2759d32f944ed4227336c/tests/test_q_persona.py#L17-L20)

