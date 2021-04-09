# What is ktor? 
`Ktor is a framework to easily build connected applications – web applications, HTTP services, mobile and browser applications. Modern connected applications need to be asynchronous to provide the best experience to users, and Kotlin coroutines provide awesome facilities to do it in an easy and straightforward way` 

# Getting Started 
- we can use **starter generator** to build project 
    - go to [starter](https://start.ktor.io/)
    - choose:
        - from Content Negotiation -> (GSON, Content Negotiation)
        - from Features ->  (Routing)
    - click build, will download (.zip) extract it 
    - open with intellij IDE

- **Or** build it from scratch [you can clone [repo](https://github.com/MahmoudMabrok/ktor-student-api)] 

# What we used 
- **Netty**: a server engine
- **Content Negotiation** used to: 
    - Handle Accept and Content-Type headers
    - Serializing/deserializing the content in the specific format by (kotlinx.serialization library or  external ones, such as Gson and Jackson)


# Getting started 
## Main method 
```
fun main(args: Array<String>): Unit = io.ktor.server.netty.EngineMain.main(args)

```
## add Content Negotiation
``` kotlin
@kotlin.jvm.JvmOverloads
fun Application.module(testing: Boolean = false) {
    install(ContentNegotiation) {
        json ()
    }
}

```

## Routing
- here we define our routs of app 
    
    ``` kotlin
    routing {
            // root Route [we can say Home page]
            get("/"){
                call.respondText("HELLO WORLD")
            }
    
    ```
- we can add a route with its Http methods [get,post, delete]
``` kotlin 

     // build route for student
        route("/student"){

            // get request to this route
            get {
                // check if there is students or not
                if (students.isNotEmpty()){
                    call.respond(students)
                }else{
                    call.respondText("Sorry no students added yet", status = HttpStatusCode.NotFound)
                }
            }

            // accept id of studnet
            get("{id}"){
                // check if request has `id` parameter or not
                val id = call.parameters["id"] ?: return@get call.respondText("Missing Paramater [id]", status = HttpStatusCode.BadRequest)
                // check exist of student
                val student = students.find { it.id == id } ?: return@get call.respondText("No studend with id $id",status = HttpStatusCode.NotFound )
                // return that student
                call.respond(student)
            }

            // add a student
            post {
                try {
                    // `receive` will get content from request and convert it to Student object
                    val student = call.receive<Student>()
                    students.add(student)
                    call.respondText("Added " , status = HttpStatusCode.Created)
                } catch (e: Exception) {
                    call.respondText("Error ${e.message}",status = HttpStatusCode.BadRequest)
                }
            }

            // delete a student with `id`
            delete("{id}"){
                val id = call.parameters["id"] ?: return@delete call.respondText("Missing Paramater [id]", status = HttpStatusCode.BadRequest)
                val student = students.find { it.id == id } ?: return@delete call.respondText("No students with id $id",status = HttpStatusCode.NotFound )
                students.remove(student)
                call.respondText("Deleted" , status = HttpStatusCode.Accepted)
            }


        }

```


## Notes 
- we will need tools like **Postman** to test our app especialy POST requests
- we post request, we should set Content-Type to `application/json`

## screenshots 