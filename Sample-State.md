```javascript

{
  entities: {
    tasks: {
      1: {
        id: 1,
        creatorId: 1,
        projectId: 1, 
        name: "task1",
        assigneeId: 1,
        dueDate: "2020-05-08";
        description: "hunter2",
        done: false
      },
      2: {
        id: 2,
        creatorId: 1,
        projectId: 1, 
        name: "task2",
        assigneeId: 2,
        dueDate: "2020-05-08";
        description: "something something",
        done: false
      }
    },

    projects: {
      1: {
        id: 1,
        teamId: 1
        name: 'Project Manhattan',
        description: "stuff is being made here"
      },
      2: {
        id: 2,
        teamId: 1
        name: 'Project Brooklyn',
        description: "stuffed potato"
      }
    },

    teams: {
      1: {
        id: 1,
        name: "best TAs",
        description: "no description necessary"
      },
      2: {
        id: 2,
        name: "best circle",
        description: "no description necessary"
      }

    },

    users: {
      1: {
        id: 1,
        name: "David Dickinson",
        email: "ddickinson@appacademy.io"
        teamIds: 1
      },
      2: {
        id: 2,
        name: "Peter Kim",
        email: "pkim@appacademy.io"
        teamIds: [1, 2]
      },

    },

  },
  
  session: {
    id: 1
  },

  errors: {
    session: []
  }
}