Avant on devait faire les copier/coller "à la main" :  
```c++
	ifstream src("test.txt", ios::binary);
	ofstream dst("tests.txt", ios::binary);

	dst << src.rdbuf();

	src.close();
	dst.close();
```
Et pour les répertoires on devait utiliser des fonctions spécifique à l'OS (API win32).  

Maintenant c++ 17 fait toute la manipulation de fichier pour nous !  
https://en.cppreference.com/w/cpp/filesystem/create_directory  
https://en.cppreference.com/w/cpp/filesystem/copy  