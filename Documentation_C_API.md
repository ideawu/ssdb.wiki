```
#include "link.h"

Link *link = Link::connect(ip, port);
link->send("get", "a");
link->flush();
while(1){
	const std::vector<Bytes> *req = link->recv();
	if(req == NULL){
		break; // error
	}else if(req->empty()){
		link->read();
	}else{
		// finish receive	
	}
}
```
