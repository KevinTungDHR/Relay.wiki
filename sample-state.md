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
        subscribeable_id: 1,
        subscribeable_type: 'workspace',
      },
      6: {
        id: 6,
        userId: 3,
        subscribeable_id: 1,
        subscribeable_type: 'channel',
      },
      7: {
        id: 7,
        userId: 3,
        subscribeable_id: 3,
        subscribeable_type: 'channel',
      },
      9: {
        id: 9,
        userId: 3,
        subscribeable_id: 5,
        subscribeable_type: 'group chat',
      }
    },
    workspaces: {
      1: {
        id: 1,
        name: 'Dunder Mifflin',
        url: 'Dunder-Mifflin.relay.com',
        owner: 6,
      }
    },
    channels: {
      1: {
        id: 1,
        name: 'Scranton Branch',
        description: 'Channel for all Scranton employees',
        admin: 5,
        workspaceId: 1,
        public: true,
      },
      3: {
        id: 3,
        name: 'Finer Things Club',
        description: 'Bookclub to discuss finer things',
        admin: 3,
        workspaceId: 1,
        public: false
      },
      5: {
        id: 5,
        name: 'Jim\'s barbeque',
        description: 'Don\'t tell michael',
        admin: 1,
        workspaceId: 1,
        public: false,
      }
    },
    directChat: {
      1: {
        id: 1,
        userOneId: 1,
        userTwoId: 3,
        workspaceId: 1
      },
      2: {
        id: 2,
        userOneId: 3,
        userTwoId: 5,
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
        workspace_id: 1
      }
    },
    messages: {
      320: {
        id: 320,
        body: 'Can I bring some wine?',
        author_id: 4,
        messageable_type: 'channel',
        messageable_id: 5
      },
      321: {
        id: 321,
        body: 'Why isn\'t Michael coming?',
        author_id: 2,
        messageable_type: 'channel',
        messageable_id: 5
      },
      325: {
        id: 325,
        body: 'I think Michael fell asleep',
        author_id: 1,
        messageable_type: 'direct chat',
        messageable_id: 1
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