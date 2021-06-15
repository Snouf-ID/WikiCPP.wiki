J'ai un ptr sur fonction, la fonction :

```c++
void GLAPIENTRY toto_func_name (float* tab) {}

float * matrix_value;
PROC fonction = getProcAdress("tototruc"); //fonction utilitaire perso, pas vrai getproc
```
La fonction utilitaire me retourne le ptr de cette fonction mais cast en type PROC ( typedef INT_PTR _stdcall *Proc)

Je peux :

```c++
reinterpret_cast<void (*)(float const*)>(fonction)(matrix_value);
```
Pour faire le call !