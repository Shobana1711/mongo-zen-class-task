use zen_class_db

db.users.insertMany([
{
    user_id: 1,
    name: "Ramya",
    email: "ramya@gmail.com",
    batch: "B40",
    mentor_id: 101
},
{
    user_id: 2,
    name: "Priya",
    email: "priya@gmail.com",
    batch: "B40",
    mentor_id: 102
}
])

db.codekata.insertMany([
{
    user_id: 1,
    problems_solved: 120
},
{
    user_id: 2,
    problems_solved: 95
}
])

db.attendance.insertMany([
{
    user_id: 1,
    date: ISODate("2020-10-16"),
    status: "Absent"
},
{
    user_id: 2,
    date: ISODate("2020-10-20"),
    status: "Present"
}
])

db.topics.insertMany([
{
    topic_id: 1,
    topic: "HTML",
    date: ISODate("2020-10-10")
},
{
    topic_id: 2,
    topic: "JavaScript",
    date: ISODate("2020-10-25")
}
])
db.tasks.insertMany([
{
    task_id: 1,
    topic_id: 1,
    task: "HTML Task",
    date: ISODate("2020-10-10"),
    submitted: false,
    user_id: 1
},
{
    task_id: 2,
    topic_id: 2,
    task: "JS Task",
    date: ISODate("2020-10-25"),
    submitted: true,
    user_id: 2
}
])

db.company_drives.insertMany([
{
    drive_id: 1,
    company: "Infosys",
    drive_date: ISODate("2020-10-20"),
    students_appeared: [1,2]
},
{
    drive_id: 2,
    company: "TCS",
    drive_date: ISODate("2020-10-30"),
    students_appeared: [1]
}
])

db.mentors.insertMany([
{
    mentor_id: 101,
    mentor_name: "Rahul",
    mentee_count: 20
},
{
    mentor_id: 102,
    mentor_name: "Divya",
    mentee_count: 10
}
])

db.topics.find({
    date: {
        $gte: ISODate("2020-10-01"),
        $lte: ISODate("2020-10-31")
    }
})

db.tasks.find({
    date: {
        $gte: ISODate("2020-10-01"),
        $lte: ISODate("2020-10-31")
    }
})

db.company_drives.find({
    drive_date: {
        $gte: ISODate("2020-10-15"),
        $lte: ISODate("2020-10-31")
    }
})
db.company_drives.aggregate([
{
    $lookup: {
        from: "users",
        localField: "students_appeared",
        foreignField: "user_id",
        as: "students"
    }
}
])
db.codekata.aggregate([
{
    $lookup: {
        from: "users",
        localField: "user_id",
        foreignField: "user_id",
        as: "user_details"
    }
}
])

db.mentors.find({
    mentee_count: { $gt: 15 }
})

db.attendance.aggregate([
{
    $match: {
        status: "Absent",
        date: {
            $gte: ISODate("2020-10-15"),
            $lte: ISODate("2020-10-31")
        }
    }
},
{
    $lookup: {
        from: "tasks",
        localField: "user_id",
        foreignField: "user_id",
        as: "task_details"
    }
},
{
    $unwind: "$task_details"
},
{
    $match: {
        "task_details.submitted": false
    }
},
{
    $count: "absent_and_not_submitted"
}
])