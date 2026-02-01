Regras são a lógica de negócio. Elas seguem a estrutura: SE (condições) ENTÃO (ações).


Python

@Rule(Pattern(Paciente, temperatura__gt=37.5))
def diagnosticar_febre(self, p):
    print(f"O paciente {p.nome} está com febre.")