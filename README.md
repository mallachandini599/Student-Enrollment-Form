# Student-Enrollment-Form
{
    "Roll-No"= "123456",
    "Full-Name"= "Chandini",
    "Class"= "10",
    "Birth-Date"= 11/02/1997,
    "Address"=" Visakhapatnam",
    "date"= "20/08/2025",
}


    document.getElementById('enrollForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const formData = new FormData(e.target);
      const studentData = {};
      formData.forEach((value, key) => studentData[key] = value);

      fetch("https://api.jsonpowerdb.com/api/insert", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "jpdb-token": "YOUR_API_TOKEN"
        },
        body: JSON.stringify({
          token: "YOUR_API_TOKEN",
          dbName: "SCHOOL-DB",
          rel: "STUDENT-TABLE",
          jsonStr: JSON.stringify(studentData)
        })
      })
      .then(res => res.json())
      .then(data => alert("Student enrolled successfully!"))
      .catch(err => alert("Error: " + err));
    });
