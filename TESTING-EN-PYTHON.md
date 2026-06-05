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

[tests/test_q_persona.py](https://github.com/GeronimoAv/pruebas_unitarias_Python/blob/pruebas/tests/test_q_persona.py#13)
https://github.com/GeronimoAv/pruebas_unitarias_Python/commits?author=GeronimoAv
<img alt="imagen" src="https://github.com/user-attachments/assets/db75d548-04f8-42d5-80d3-f8707cbacc66" />
