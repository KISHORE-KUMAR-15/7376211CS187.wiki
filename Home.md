Welcome to the 7376211CS187 wiki!
Microservices using Go-lang
# Installing vs code

From https://code.visualstudio.com/ download and install

# Installing Go-lang

From https://go.dev/dl/ download and install

![cmd](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/02d19f82-d3b4-4ab7-8edf-2342bc8957a9)

# Installing Postman

From https://www.postman.com/

![image](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/ce05ef5d-bc2c-4498-b104-7cd3a4ca470d)

# code in main.go

package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {

	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Kishore Kumar k")
	})

	http.HandleFunc("/Dept", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "im from CSE")
	})

	http.HandleFunc("/Rollnum", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376211cs187")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

# postman

![apiot2](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/924afd55-a089-451f-b4a9-123fcc81d827)
 # chrome

![chrot](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/6ff308c7-4ed9-4782-acc1-1a70d5de0752)

# screenshots of Docker implementation

![cd1](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/fb17914e-ac5c-46e1-8aa6-5be9e1fd6d75)

![cd2](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/eba7de3d-2c35-4ca9-b5cf-0372173772d0)

![cd3](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/ba9ee3b9-7dd9-4e71-b4a6-2e0c81f18fef)

![hub](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/683353b5-def4-425c-99fb-3aa1fd023ade)


# push the directory into github 

![ter1](https://github.com/KISHORE-KUMAR-15/7376211CS187/assets/102452485/a9bfdf87-2a18-44a3-8279-e6472c1cfb43)

#


