# Purpose

To translate a class and related value, representing temperature in Centigrades, to a class and value represented in Fahrenheit.

# Pseudocode

    tree = parseQuery(query)
    Tc = tree.searchElement("ns:TempInC")
    if Tc is empty: end
    var = Tc.getSubjectPath()

    newValue = EDOAL.entity.transformation(var.value())
    var.update(newValue)
