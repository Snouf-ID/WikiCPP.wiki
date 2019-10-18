Incrémenter un float n'est pas simple : si la valeur est plus petite que le epsilon local, rien ne ce passe, plus grand et on rate des valeurs intermédiaires en fonction du rang ( le std::epsilon_limite est que sur le palier 1.0 -> valeur suivante, la précision float varie.. Il y a autant de nombre float possible entre 0 et 1 que sur toute les autre valeurs possible).

Une fonction intrinsèque système pour répondre à ce soucis :  

nextAFloatValue = nextafterf(aFloatValue, std::numeric_limits::max());  

https://en.cppreference.com/w/cpp/numeric/math/nextafter