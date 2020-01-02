```javascript
{
	 entities: {
	 	users: {
	 		1: {
		 		id: 1,
		 		username: "frog",
		 		email: "shmily40686@gmail.com",
		 		first_name: "Xiaowen",
		 		last_name: "Ling",
		 		password_digest: "12345678",
		 		session_token: "12345678",
		 		created_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
		 		updated_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
		 	},
		 	10: {
		 		id: 10,
		 		username: "Mr.Teacher",
		 	},
	 	},
	 	courses: {
	 		1: {
		 		id: 1,
		 		title: "react",
		 		subtitle: "An introduction",
		 		teacher_id: 10,
		 		price: 10000,
		 		rating: 4,
		 		rating_count: 2,
		 		student_count: 5,
		 		languages: "English",
		 		learning_goals: "Learn the basic of the React library and how to architect a SPA using it.",
		 		requirements: "An intermediate understanding of JavaScript will be required.",
		 		description: "In this course, we will learn the difference between stateless and stateful components. We will also understand how to make modular components.",
		 		created_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
		 		updated_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
		 	},
		 	2: {
		 		id: 2,
		 		title: "Preact",
		 		subtitle: "A lightweight React replacement",
		 		price: 10000,
		 		rating: 3,
		 		rating_count: 5,
		 		student_count: 5,
		 	},
		},
		courseContent: {
	 		1: {
	 			id: 1,
	 			course_id: 1,
	 			index: 0,
	 			created_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 			updated_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 		},
	 		2: {
	 			id: 2,
	 			course_id: 1,
	 			index: 1,
	 			created_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 			updated_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 		},
	 	},
	 	video: {
	 		1: {
	 			id: 1,
	 			course_content_id: 1,
	 			title: "ReactJS Basics - #1 What is React?",
	 			url: "https://www.youtube.com/watch?v=JPT3bFIwJYA",
				duration: 316,
				index: 0,
				created_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
				updated_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 		},
	 		2: {
	 			id: 2,
	 			course_content_id: 2,
	 			title: "ReactJS Basics - #2 Setup Workspace with Webpack",
	 			url: "https://www.youtube.com/watch?v=uextYhQGP6k",
				duration: 1578,
				index: 0,
				created_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
				updated_at: "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
			},
				
	 	},
	 	review: {
	 		{
	 			id: 1,
				course_id: 1,
				user_id: 1,
				rating:	3,
				body: "This course was ok. I think the other review was over exaggerating...",
				created_at:	"Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
				updated_at:	"Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 		},
	 		{
	 			id: 1,
				course_id: 1,
				user_id: 10,
				rating:	5,
				body: "This course is the best!!",
				created_at:	"Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
				updated_at:	"Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)",
	 		},
	 	}

	 },
	 ui: {
	 	loading: true/false
	 },
	 errors: {
	 	login: ["Incorrect username/password combination"]
	 }
}
```