# programa-python-FASE5_PROBLEMA3
Problema 3: Se dispone de una matriz que contiene información de inventario
# Fundamentos de Programación (213022)
# Programa para controlar el inventario
# Problema 3 - Fase 5

# Matriz con los datos de los articulos
inventario = [
    [101, "Lapiz", 5, 10],
    [102, "Borrador", 15, 10],
    [103, "Regla", 3, 8],
    [104, "esfero", 6, 12],
    [105, "Marcador", 20, 15]
]

# Funcion para calcular la cantidad que se debe pedir
def calcular_reabastecimiento(stock_actual, stock_minimo):

    if stock_actual < stock_minimo:
        cantidad = stock_minimo - stock_actual
    else:
        cantidad = 0

    return cantidad


# Mostrar el informe del inventario
print("====================================")
print("       ***CONTROL DE INVENTARIO***")
print("====================================")

for articulo in inventario:

    codigo = articulo[0]
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]

    cantidad_pedir = calcular_reabastecimiento(
        stock_actual, stock_minimo
    )

    print("Codigo:", codigo)
    print("Articulo:", nombre)
    print("Stock actual:", stock_actual)
    print("Stock minimo:", stock_minimo)
    print("Cantidad a solicitar:", cantidad_pedir)
    print("------------------------------------")

print("Proceso finalizado.")
