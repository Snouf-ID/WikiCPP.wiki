J'ai une class (data_manager_feature) que je veux comme friend d'une autre (GroupCollection).  
Comme GroupCollection est défini comme suit :  
```c++
namespace va {

	class GroupCollection {
	public:
		friend class data_manager_feature;
```
Le friend ne marche pas. Il faut spécifier :  
```c++
class data_manager_feature;
```  
en haut du fichier GroupCollection, sinon il cherchera une class data_manager_feature dans le namespace va !