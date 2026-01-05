#                           Many to Many Model Relations 
#                           ============================

🟢 Many-to-Many Relation
------------------------
Example: Student ↔ Course

Meaning:

. Ek student multiple courses le sakta hai
. Ek course me multiple students ho sakte hain

<-------------------------------------------------------------------------------->

🟡 Approach 1: Simple (HABTM-style)

⚠️ Learning ke liye theek
⚠️ Production ke liye avoid

📁 Structure

models/
 ├── Student.js
 └── Course.js
routes/
 ├── studentRoutes.js
 └── courseRoutes.js

Relation:
---------
Student hasMany Courses
Course hasMany Students

⚠️ Problem is approach me:
-------------------------
-> Duplicate data
-> Sync problems
-> Extra fields add nahi kar sakte (date, grade, etc.)

<-------------------------------------------------------------------------------->

🟢 Approach 2: Recommended (Join / Through Model) 🔥🔥

Example:
--------
Student ──< Enrollment >── Course

📁 Structure

models/
 ├── Student.js
 ├── Course.js
 └── Enrollment.js
routes/
 ├── studentRoutes.js
 ├── courseRoutes.js
 └── enrollmentRoutes.js

* Hum isi approach ko follow karenge.

* Ab hum 2-models ke beech "many to many" relation ko develop krenge.

==================================================================================

1. Lekin hmara ye project abhi filhal yhi "one_to_many" project hai 
   mtlb same hai kyuki humne copy kiya hai bas naam hi toh folder 
   ka change kr diya hai usse project thodi naa change ho jayega.

   Agr hum apne es project mai koi change krke ise deploy krenge toh 
   ye GITHUB pr same es 'one_to_many' waali repo mai push ho jayega.

   Lekin hum aisa nhi chahte hume ise alg se push krna hai.

* Toh iske liye sbse pehle hume es project mai se '.git' folder ko hatana 
  pdega kyuki abhi .git folder same hai, es project k liye hume new .git 
  folder banana hai toh pehle old waale ko remove krna padega.

  Toh uski command hai:

Command:
--------

=> rm -rf .git

=> git status

fatal: not a git repository (or any of the parent directories): .git

* Toh ab .git folder hat gaya hai yaani ab ye git repo nhi hai toh hum 
  ab ise starting se ek new git repo banayenge.

<-------------------------------------------------------------------------------->

* Ab hum apne es project ko git repo banayenge:

Commands:
---------

=> git init

=> git status

================================================================================

2. Lekin hume apne es project ke liye new DB chyiae toh uske liye ab hum
   kya krenge:

   .env file mai jayenge.

=> .env  // Or isme last mai ye name ('many_to_many') add kr 
            denge.

# URL of Local MongoDB Server
MONGODB_URL_LOCAL = mongodb://localhost:27017/many_to_many

================================================================================

#                                   POSTMAN:
#                                   ========

STEP 1️⃣ Create Student
----------------------

3. Ab hum student create krenge:

=> many_to_many => POST => http://localhost:3000/student => Body => raw => JSON

{
    "name": "Ishan"
}

=> Send

O/P:
----
{
    "name": "Ishan",
    "_id": "695b703a45f19e22a1224e83",
    "__v": 0
}

----------------------------------------------------------------------------------

STEP 2️⃣ Create Course
---------------------

=> many_to_many => POST => http://localhost:3000/course => Body => raw => JSON

{
    "title": "Node.js"
}

=> Send

O/P:
----
{
    "title": "Node.js",
    "_id": "695b70d245f19e22a1224e85",
    "__v": 0
}

----------------------------------------------------------------------------------

3️⃣ Enroll Student
-----------------

* Ab hum student ko course mai yaa course ko student mai enroll krenge:

=> many_to_many => POST => http://localhost:3000/enrollment => Body => raw => JSON

{
  "student": "695b703a45f19e22a1224e83",
  "course": "695b70d245f19e22a1224e85"
}

=> Send => 

O/P:
----
{
    "student": "695b703a45f19e22a1224e83",
    "course": "695b70d245f19e22a1224e85",
    "_id": "695b71e345f19e22a1224e87",
    "enrolledAt": "2026-01-05T08:10:11.030Z",
    "__v": 0
}

----------------------------------------------------------------------------------

4️⃣ Get Student ke Courses
-------------------------

=> many_to_many => GET => http://localhost:3000/enrollment/student
                          /695b703a45f19e22a1224e83

=> Send

O/P:
----
[
    {
        "_id": "695b71e345f19e22a1224e87",
        "student": "695b703a45f19e22a1224e83",
        "course": {
            "_id": "695b70d245f19e22a1224e85",
            "title": "Node.js",
            "__v": 0
        },
        "enrolledAt": "2026-01-05T08:10:11.030Z",
        "__v": 0
    }
]

----------------------------------------------------------------------------------

5️⃣ Get Course ke Students
-------------------------

=> many_to_many => GET => http://localhost:3000/enrollment/course
                          /695b70d245f19e22a1224e85

=> Send

O/P:
----
[
    {
        "_id": "695b71e345f19e22a1224e87",
        "student": {
            "_id": "695b703a45f19e22a1224e83",
            "name": "Ishan",
            "__v": 0
        },
        "course": "695b70d245f19e22a1224e85",
        "enrolledAt": "2026-01-05T08:10:11.030Z",
        "__v": 0
    }
]

🧠 Why this is BEST approach (Interview GOLD)
---------------------------------------------
✔ No duplication
✔ Easy queries
✔ Extra fields add kar sakte ho
✔ Clean design
✔ Scales well

==================================================================================

4. Ab GITHUB pr jaa kr new repo create krenge:

Ab local git repo ko remote se kaise connect kare ??

jaise GitHub se kyuki hume hmara code ab online kahi par rakhna 
hai or uske liye GitHub ek free hoisting service provide krta 
hai code ko save or manage karne ke liye:
   
STEPS:
------
=> google => github => signin => email
                                 password

* Ab hum ek new repo banayenge:
-------------------------------

=> new repository => Repository name => many_to_many

=> public => create repository

Command:
--------
git remote add origin https://github.com/IshanYadav1008/many_to_many.git

* Ab hmri local repo, remote repo se connect ho chuki hai.

==================================================================================

* Ab hum apni local repo ko push krenge:

Commands:
---------

=> git status

=> git add .

=> git commit -m "Applied many to many relation between 2 models using 3rd model"

=> git push origin master