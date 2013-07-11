```cpp
#include "link.h"
const std::vector<Bytes> *resp = link->request("get", "a");
if(resp == NULL){
	// error
}else{
	// ok
}
```
