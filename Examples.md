# Purpose

To translate a class and related value, representing temperature in Centigrades, to a class and value represented in Fahrenheit.

# Sparql definition of a triple

We define a `triple` as a pattern that:
* occurs within à `TriplesBlock`;
* consists, in its rendering separated by spaces, of either:
  * three elements, 
    * which, 
    * the first representing the `subject`
    * the second representing the `property` 
    * the third representing the `object`
    * terminated by:
      * a dot `.`. Then, the triple has been defined.
      * a semicolon `;` followed by a `triple` that consists of two elements.
      * a comma `,` followed by a `triple` that consists of one element.
  * two elements

   


# Pseudocode

    tree = parseQuery(query)
    Tc = tree.searchElement("ns:TempInC")
    if Tc is empty: end
    var = Tc.getSubjectPath()

    newValue = EDOAL.entity.transformation(var.value())
    var.update(newValue)
