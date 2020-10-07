```js 
{
  entities: {
    flashcards: {
      1: {
        id: 1,
        deck_id: 1,
        front_side: "story",
        back_side: "an account of imaginary or real people and events told for entertainment",
        created_at: Tue Mar 24 2020 17:15:07 GMT-0700 (Pacific Daylight Time),
        updated_at: Tue Mar 24 2020 17:15:07 GMT-0700 (Pacific Daylight Time)
      },
      2: {
        id: 2,
        deck_id: 1,
        front_side: "author",
        back_side: "a writer of a book, article, or report",
        created_at: Tue Mar 24 2020 17:20:12 GMT-0700 (Pacific Daylight Time),
        updated_at: Thu Mar 26 2020 09:18:24 GMT-0700 (Pacific Daylight Time)
      },
      3: {
        id: 3,
        deck_id: 2,
        front_side: "business",
        back_side: "a usually commercial or mercantile activity engaged in as a means of livelihood",
        created_at: Tue May 18 2020 20:20:12 GMT-0700 (Pacific Daylight Time),
        updated_at: Tue Mar 18 2020 20:20:12 GMT-0700 (Pacific Daylight Time)
      }
    },
    decks: {
      1: {
        id: 1,
        creator_id: 19,
        title: english terms,
        creator_name: Amelia Sitter,
      },
      7: {
        id: 7,
        creator_id: 25,
        title: exquisite drinks,
        creator_name: Julia Wang,
      }
    },
    users: {
      11: {
        id: 11,
        email: bobbyBo@yahoo.com,
        date_of_birth: 11/22/98,
        location: San Francisco,   
        school_name: Villanova University,
        company_name: Google,
      },
      25: {
        id: 25,
        email: juliaWang@gmail.com,,
        date_of_birth: 10/05/07,
        location: San Francisco,   
        school_name: Harvard University,
        company_name: App Academy
      },
      33: {
        id: 33,
        email: kloe1202@gmail.com,
        date_of_birth: 07/22/86,
        location: Liberl,   
        school_name: Jenis Royal Academy,
        company_name: Grancel Government Operations
    }
  },
    card_user: {
      34: {
        card_user_id, 33,
        card_id: 2    
      },
      23: {
        card_user_id, 11,
        card_id: 12 
      }
    },
    decks_studied_by_users: {
      16: {
        user_id, 33,
        deck_id: 1   
      },
      23: {
        user_id, 11,
        deck_id: 7 
      }
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    flashcardForm: ["Front and back of card have to be filled"],
  },
  session: { currentUserId: 33 }
}
```