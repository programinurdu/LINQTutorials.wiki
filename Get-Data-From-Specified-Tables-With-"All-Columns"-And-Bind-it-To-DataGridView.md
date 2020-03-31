The code is below.

List<Student> students = new List<Student>();

using (LINQTestContext db = new LINQTestContext())
{
     // Get the data
     students = db.Students.ToList();
}

StudentsDataGridView.DataSource = students;
