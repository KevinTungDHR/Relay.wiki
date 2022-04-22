```Javascript
{
  entities:{
    users: {
      1: {
        id: 1,
        email: 'JimHalpert@DunderMifflin.com',
        displayName: 'Big Tuna'
      },
      2: {
        id: 2,
        email: 'DwightShrute@DunderMifflin.com',
        displayName: 'Assistant Manager'
      },
      3: {
        id: 3,
        email: 'PamBeesly@DunderMifflin.com',
        displayName: 'Beesly'
      },
      4: {
        id: 4,
        email: 'OscarMartinez@DunderMifflin.com',
        displayName: 'Oscar'
      },
      5: {
        id: 5,
        email: 'MichaelScott@DunderMifflin.com',
        displayName: 'Michael Scarn'
      },
      6: {
        id: 6,
        email: 'DavidWallace@DunderMifflin.com',
        displayName: 'David Wallace'
      }

    },
    subscriptions: {
      5: {
        id: 5,
        userId: 3,
        subscribeableId: 1,
        subscribeableType: 'workspace',
      },
      6: {
        id: 6,
        userId: 3,
        subscribeableId: 1,
        subscribeableType: 'channel',
      },
      7: {
        id: 7,
        userId: 3,
        subscribeableId: 3,
        subscribeableType: 'channel',
      },
      9: {
        id: 9,
        userId: 3,
        subscribeableId: 5,
        subscribeableType: 'group chat',
      },
      10: {
        id: 10,
        userId: 3,
        subscribeableId: 1,
        subscribeableType: 'direct chat',
      },
      11: {
        id: 11,
        userId: 3,
        subscribeableId: 2,
        subscribeableType: 'direct chat',
      },
    },
    workspaces: {
      1: {
        id: 1,
        name: 'Dunder Mifflin',
        url: 'Dunder-Mifflin.relay.com',
        ownerId: 6,
      }
    },
    channels: {
      1: {
        id: 1,
        name: 'Scranton Branch',
        description: 'Channel for all Scranton employees',
        adminId: 5,
        workspaceId: 1,
        public: true,
      },
      3: {
        id: 3,
        name: 'Finer Things Club',
        description: 'Bookclub to discuss finer things',
        adminId: 3,
        workspaceId: 1,
        public: false
      },
      5: {
        id: 5,
        name: 'Jim\'s barbeque',
        description: 'Don\'t tell michael',
        adminId: 1,
        workspaceId: 1,
        public: false,
      }
    },
    directChat: {
      1: {
        id: 1,
        workspaceId: 1
      },
      2: {
        id: 2,
        workspaceId: 1
      }
    },
    groupChat: {
      2: {
        id: 2,
        workspaceId: 1
      },
      5: {
        id: 5,
        workspaceId: 1
      },
      7: {
        id: 7,
        workspaceId: 1
      }
    },
    threads: {
      1: {
        id: 1,
        parent_message: 320,
        workspaceId: 1
      }
    },
    messages: {
      320: {
        id: 320,
        body: 'Can I bring some wine?',
        authorId: 4,
        messageableType: 'channel',
        messageableId: 5
      },
      321: {
        id: 321,
        body: 'Why isn\'t Michael coming?',
        authorId: 2,
        messageableType: 'channel',
        messageableId: 5
      },
      325: {
        id: 325,
        body: 'I think Michael fell asleep',
        authorId: 1,
        messageableType: 'direct chat',
        messageableId: 1
      }
    }

  },

  ui: {
    loading: true/false,
    modal: true/false,
    modalId: 1
  },
  errors: {
    login: ['Invalid username/password'],
    messagePrivilege: ['You do not have the permissions to send messages']
  },
  session: {
    currentUserId: 3
  }
}
```