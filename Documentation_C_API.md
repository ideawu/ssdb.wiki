```cpp
#include "link.h"

Link *link = Link::connect(ip, port);
link->send("get", "a");
link->flush();
while(1){
	const std::vector<Bytes> *resp = link->recv();
	if(resp == NULL){
		break; // error
	}else if(resp->empty()){
		link->read();
	}else{
		// finish receive	
	}
}
```

You can wrap `recv` in a function:

```cpp
const std::vector<Bytes> *ssdb_recv(Link *link){
	while(1){
		const std::vector<Bytes> *resp = link->recv();
		if(resp == NULL){
			return NULL; // error
		}else if(resp->empty()){
			link->read();
		}else{
			return resp;	
		}
	}
}
```

So codes above could be more simpler

```cpp
Link *link = Link::connect(ip, port);
link->send("get", "a");
link->flush();
const std::vector<Bytes> *resp = ssdb_recv(link);
```