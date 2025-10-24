# nana tech tutorial

https://www.youtube.com/watch?v=yyUHQIec83I&t=12s

# 21/10/2025

# 1. Create first app
1. Create the folder for the app (makdir <app-name>)
2. cd <app-name>
3. go mod init <app-name>
4. first go app:

package main

import "fmt"

func main() {
 // Entry point for the booking application
 fmt.Println("Welcome to the Booking Application!")
}

"fmt" => is a package that contains functions or classes that we can use.


# 2. Variables:
 var conferenceName string = "Go Conference"
 const conferenceTickets int = 50
 var remainingTickets int = 50

 fmt.Println("Welcome to the", conferenceName, "Booking Application!")
 fmt.Println("We have a total of", conferenceTickets, "tickets and", remainingTickets, "are still available.")
 fmt.Println("Get your tickets here to attend")


# 3. Print format:
ex:
 fmt.Printf("Welcome to the %v Booking Application!\n", conferenceName)

* Its a like C++, %v, represent the variable


# 4. variables:

 var conferenceName string = "Go Conference"
 conferenceName1 := "Go Conference" // short variable declaration
 const conferenceTickets int = 50
 var remainingTickets uint = 50

* uint prevence that a negative value is assigned to the variable

# 5. Get user input

 var userName string
 var userTickets int
 // ask the user for their name
 fmt.Println("Please enter your name:")
 fmt.Scan(&userName)
 userTickets = 2

 fmt.Printf("Thank you %v for booking %v tickets. You will receive a confirmation email shortly.\n", userName, userTickets)


ex:
 var firstName string
 var lastName string
 var email string
 var userTickets int
 // ask the user for their name
 fmt.Println("Please enter your name:")
 fmt.Scan(&firstName)
 fmt.Println("Please enter your last name:")
 fmt.Scan(&lastName)
 fmt.Println("Please enter your email:")
 fmt.Scan(&email)
 fmt.Println("Please enter number of tickets:")
 fmt.Scan(&userTickets)

 fmt.Printf("Thank you %v %v for booking %v tickets. You will receive a confirmation email at %v\n", firstName, lastName, userTickets, email)

# 6. Booking Logic

 remainingTickets = remainingTickets - uint(userTickets)
 fmt.Printf("%v tickets remaining for %v\n", remainingTickets, conferenceName)

* in Go you can not do math operation amound different data types, that is why remainingTickets is cast into "uint"

# 7. Arrays and Slices

//declare an array
 var bookings [50]string
 //add a name in the first index:
  bookings[0] = firstName + " " + lastName
 fmt.Printf("Whole array: %v\n", bookings)
 fmt.Printf("First value: %v\n", bookings[0])
 fmt.Printf("array type: %T\n", bookings)
 fmt.Printf("Array length: %v\n", len(bookings))

* Slice is just like array but without assign a value:
 var bookings []string
  bookings := []string{} // sintetic way to declare a slice
 bookings = append(bookings, firstName+" "+lastName)

# 8. Loops is Go

   firstNames := []string{}
  for _, booking := range bookings {
   var names = booking
   firstNames = append(firstNames, names)
  }
  fmt.Printf("The first names of bookings are: %v\n", firstNames)

# 9. If Condiction
// Stop de program
  if remainingTickets == 0 {
   fmt.Println("Our conference is booked out. Come back next year.")
   break
  }
// Inform the user about the ask tickets that are available
  if userTickets > int(remainingTickets) {
   fmt.Printf("We only have %v tickets remaining, so you can't book %v tickets\n", remainingTickets, userTickets)
   continue
  }

# 10. User input validation

  if isValidName && isValidEmail && isValidTicketNumber {
   remainingTickets = remainingTickets - uint(userTickets)
   bookings = append(bookings, firstName+" "+lastName)

   fmt.Printf("%v tickets remaining for %v\n", remainingTickets, conferenceName)

   firstNames := []string{}
   for _, booking := range bookings {
    var names = booking
    firstNames = append(firstNames, names)
   }

   fmt.Printf("The first names of bookings are: %v\n", firstNames)

   // Stop de program
   if remainingTickets == 0 {
    fmt.Println("Our conference is booked out. Come back next year.")
    break
   }

  } else {
   if !isValidName {
    fmt.Println("First name or last name you entered is too short.")
   }
   if !isValidEmail {
    fmt.Println("Email address you entered doesn't contain @ sign.")
   }
   if !isValidTicketNumber {
    fmt.Println("Number of tickets you entered is invalid.")
   }
  }

# 11. functions

1. A void function

func greetUsers(conferenceName string, conferenceTickets int, remainingTickets uint) {
 fmt.Printf("Welcome to the %v Booking Application!\n", conferenceName)
 fmt.Printf("We have a total of %v tickets and %v are still available.\n", conferenceTickets, remainingTickets)
 fmt.Printf("Get your tickets here to attend %v!\n", conferenceName)
}

// call the function:
 greetUsers(conferenceName, conferenceTickets, remainingTickets)

2. function that return a string as a value

func getFirstNames(bookings []string) []string {
 firstNames := []string{}
 for _, booking := range bookings {
  var names = booking
  firstNames = append(firstNames, names)
 }
 return firstNames
}

// To call the function we asign it to a variable:
   firstNames := getFirstNames(bookings)

3. function that returns 3 values:

func validateUserInput(firstName string, lastName string, email string, userTickets int, remainingTickets uint) (bool, bool, bool) {
 isValidName := len(firstName) >= 2 && len(lastName) >= 2
 isValidEmail := strings.Contains(email, "@")
 isValidTicketNumber := userTickets > 0 && userTickets <= int(remainingTickets)
 return isValidName, isValidEmail, isValidTicketNumber
}

// This function has 3 value so we can store them in 3 variables, like this:
  isValidName, isValidEmail, isValidTicketNumber := validateUserInput(firstName, lastName, email, userTickets, remainingTickets)

4. func getUserInput() (string, string, string, uint) {
 var firstName string
 var lastName string
 var email string
 var userTickets uint
 // ask the user for their name
 fmt.Println("Please enter your name:")
 fmt.Scan(&firstName)
 fmt.Println("Please enter your last name:")
 fmt.Scan(&lastName)
 fmt.Println("Please enter your email:")
 fmt.Scan(&email)
 fmt.Println("Please enter number of tickets:")
 fmt.Scan(&userTickets)
 return firstName, lastName, email, userTickets
}

// call this function:
  firstName, lastName, email, userTickets := getUserInput()

* when functions return a value, we need to declare what the type of data that it returns. In the second example is a slice of strings and the third 3 booleans.

# 12. package Variables:

This means to declare global variables so we don't need to pass along the functions. Global variables don't allow shortcut for declaration. Like this, the amount of parameter to the function is less which makes the code cleaner and readable!

const conferenceTickets int = 50

var conferenceName string = "Go Conference"
var remainingTickets uint = 50
var bookings = []string{}

func greetUsers() {
 fmt.Printf("Welcome to the %v Booking Application!\n", conferenceName)
 fmt.Printf("We have a total of %v tickets and %v are still available.\n", conferenceTickets, remainingTickets)
 fmt.Printf("Get your tickets here to attend %v!\n", conferenceName)
}

# 13. Optimazing code. Separate the code in differente files

- Create a new folder (helper) and a new file (helper.go):

package helper

import "strings"

func ValidateUserInput(remainingTickets uint, firstName string, lastName string, email string, userTickets uint) (bool, bool, bool) {
 isValidName := len(firstName) >= 2 && len(lastName) >= 2
 isValidEmail := strings.Contains(email, "@")
 isValidTicketNumber := userTickets > 0 && userTickets <= remainingTickets
 return isValidName, isValidEmail, isValidTicketNumber
}

* I have to change the first letter of the function's name so I can export it and also include "remainingTickets" as parameter coz we don't have access anymore to the global variables in main.go (there is a way to have acces to it by exporting the variables but it makes it more complicated)

<main.go>
import (
 "booking-app/helper"
 "fmt"
)

* We have to import our local module and let the system kno that is local instead of built in ("booking-app/helper")

// call the function:

  isValidName, isValidEmail, isValidTicketNumber := helper.ValidateUserInput(remainingTickets, firstName, lastName, email, userTickets)

* For this exercise and simplicity we get rid of the helper folder and the helper.go file is next to main.go

# 14. Map:
In Go, "map" is a data type similar to dictionary in python. Just a weird syntax. In got we declare always data type which make it more complex, the number (integer) has to to converted to string. Here is the code

1. Convert "bookings" variable into a list of maps:
var bookings = make([]map[string]string, 0)
2. Create a map to store the data from the User (input)
 var userData = make(map[string]string)

 userData["firstName"] = firstName
 userData["lastName"] = lastName
 userData["email"] = email
 userData["numberOfTickets"] = strconv.FormatUint(uint64(userTickets), 10)

* we have to import the built in package to convert into a string ( "strconv")

3. Add the data to bookings variable:
 bookings = append(bookings, userData)

4. Get the firstName from the map. Same method that dictionaryin python
  firstNames = append(firstNames, booking["firstName"])

# 15. Struct:
In order to store different type of data, we use <struct> which mean stryctures. This remaind me a little bit the types in "typescript"

1. Create a variable tha store the list of structs:
var bookings = make([]UserData, 0)

2. Create the struct:
type UserData struct {
 firstName       string
 lastName        string
 email           string
 numberOfTickets uint
}

3. Create a variable to store the input data:

 var userData = UserData{
  firstName:       firstName,
  lastName:        lastName,
  email:           email,
  numberOfTickets: userTickets,
 }

4. Get the firstName. this is the same method used in javascipt:
  firstNames = append(firstNames, booking.firstName)

# 16. Simulate to send the information by email:

func sendTicket(userTickets uint, firstName string, lastName string, email string) {
 time.Sleep(5 * time.Second)
 ticket := fmt.Sprintf("%v tickets for %v %v", userTickets, firstName, lastName)
 fmt.Println("####################")
 fmt.Printf("Sending ticket:\n %v \nto email address %v\n", ticket, email)
 fmt.Println("####################")
}

* time.Sleep(5 * time.Second). Simulate a delay of 10 seconds

* <fmt.Sprintf> is used to store the printing line into a variable
 
# 17. concurrrency function.

This is very easy applied in Go, just type the "go" in front of the function that block our code (takes long time). This create a new threat and the flow continue. ex: 
   go sendTicket(userTickets, firstName, lastName, email)
