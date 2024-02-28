This questionnaire form includes 10 rosters (repeating group of questions). For example: for symptoms, there are 2 questions: _type of symptoms_ and _symptom onset date_. These two questions are within a roster and can be added(repeat) by click to “+” button. 

There is a roster within another roster, it is called nested repeat. For example: In the contact tracing section. Firstly, we find all of the locations where the case has been during the period need to investigate. At each location, we need to find all of the contacts. We can click the first “+” button to add contacts and the second “+” button to add more location. It means the roster contacts within roster location.

<img width="1043" alt="Screenshot 2024-02-28 at 4 25 32 PM" src="https://github.com/manhnguy/Contact-Tracing-for-Respiratory-Transmitted-Diseases/assets/87962720/fd754ec0-bc22-4abd-80bf-79dc7169a218">

_Picture 1: Location roster_

<img width="1051" alt="Screenshot 2024-02-28 at 4 25 16 PM" src="https://github.com/manhnguy/Contact-Tracing-for-Respiratory-Transmitted-Diseases/assets/87962720/716e77dc-3ae8-4280-86f9-1139c83ab14f">

_Picture 2: Contacts roster_

Data from this questionnaire can be exported to XLS type only. When download the data, there will be 12 spreadsheets (tables), each roster will be stored in different spreadsheets besides the main spreadsheet. We will use the word table instead of spreadsheet as below.

<img width="1159" alt="Screenshot 2024-02-28 at 4 34 52 PM" src="https://github.com/manhnguy/Contact-Tracing-for-Respiratory-Transmitted-Diseases/assets/87962720/2da0ab85-e77c-47b4-af66-fdc796e438c9">


Besides all variables we have in our form, each table will include 3 columns: **__index_**, **__parent_table_name_** and **__parent_index_**. The main table includes only 1 column **__index_**. Column **__parent_table_name_** includes the name of the table that the roster link to. We use the column **__parent_index_** in the roster to link with the parent table by column **__index_** from the parent table.

<img width="672" alt="Screenshot 2024-02-28 at 4 35 05 PM" src="https://github.com/manhnguy/Contact-Tracing-for-Respiratory-Transmitted-Diseases/assets/87962720/a00a38f1-204b-44e8-87a8-2a134176899d">


<img width="1744" alt="Screenshot 2024-02-28 at 4 40 28 PM" src="https://github.com/manhnguy/Contact-Tracing-for-Respiratory-Transmitted-Diseases/assets/87962720/ee7ad05e-920c-4064-a244-85c5bae8305f">

_Picture 3: Downloaded data_

We can use KoboconnectR  package to read data directly from server to R. Use the function kobo_xls_dl as below. The result is a list of 12 elements (Picture 4). 

    df <- kobo_xls_dl(url="kf.kobotoolbox.org", uname = "your user name", pwd = "your password", assetid = "assetid of the form", all = "false", lang = "_xml", multi_sel = "both", sleep = 3)
<img width="778" alt="Screenshot 2024-02-28 at 4 45 56 PM" src="https://github.com/manhnguy/Contact-Tracing-for-Respiratory-Transmitted-Diseases/assets/87962720/e0172a03-4b40-49ec-bd87-858ce27a2338">

_Picture 4: Data read in R

# Contact tracing form – main spreadsheet

# 