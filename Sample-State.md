  {
entities: {
    users: {
      3: {
        id: 3,
        username: "user1",
        email: "danny45@gmail.com",
        first_name: "Daniel",
        last_name: "Phantom",
        birthday: 12-12-1990,
        password_digest: "",
        session_token: ""
      }
      4: {
        id: 4,
        username: "user2",
        email: "mikey14@gmail.com",
        first_name: "Mike",
        last_name: "Tyson",
        birthday: 01-20-1995,
        password_digest: "",
        session_token: ""
      }
    spots: {
      1: {
        id: 1,
        spot_name: "A",
        location: "New York, US",
        owner_id: 3
      }
      2: {
        id: 2,
        spot_name: "B",
        location: "Toronto, Canada",
        owner_id: 4
      }

    bookings: {
      1: {
        id: 1,
        spot_id: 1,
        user_id: 4,
        check_in: 12-10-2021,
        check_out: 18-10-2021,
        edit: 00-00-0000,
        cancel: false
      }

      2: {
        id: 2,
        spot_id: 2,
        user_id: 3,
        check_in: 12-10-2021,
        check_out: 18-10-2021,
        edit: 00-00-0000,
        cancel: false
      }
    }

    reviews: {
      1: {
        id: 1,
        author_id: 3,
        spot_id: 2,
        body: "Everything about this place was fantastic!"
      }

      2: {
        id: 2,
        author_id: 4,
        spot_id: 1,
        body: "Had a wonderful time, the host was easy to communicate with!"
      }

    }

    session: { currentUserId: 3 }

    errors: {
      login: ["Incorrect username/password"],
      reviewForm: ["Review body cannot be blank"]
    }
  }
}
}