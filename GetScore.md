`Score GetScore(unsigned int index) const;`

Searches and retrieve a Score in the system by index. Throws and "Out of range" exception if the index is higher than the system's size

`Score* GetScore(const char* name, unsigned int& sizeReceiver) const;`

Given a name, it searches for all the scores with the same name in the system and return a pointer to an array. You have to introduce a "sizeReceiver" to get the amount of scores found. Note: the function does not throw an exception if no score is found, you have to check "sizeReceiver" if you want to know if it found valid scores.