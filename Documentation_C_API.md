```cpp
#include "link.h"

Link *link = Link::connect(ip, port);
const std::vector<Bytes> *resp = link->request("get", "a");
if(resp == NULL){
	// error
}else{
	// ok
}
```
