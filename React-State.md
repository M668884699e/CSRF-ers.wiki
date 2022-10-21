// Homepage
state: {
    session: {}
    channels: {}
    currentChannel: {}
    dmr: {}
    currentDmr: {}
    notifications: {
        // Bonus: Do later
    }
}

// Signup
state: {
    session: {
        user: {
            id: Integer
            userName: String
            email: String
            firstName: String
            lastName: String
        }
    }
    channels: {}
    currentChannel: {}
    dmr: {}
    currentDmr: {}
    notifications: {
        // Bonus: Do later
    }
}

// Login
state: {
    session: {
        user: {
            id: Integer
            userName: String
            email: String
            firstName: String
            lastName: String
        }
    }
    channels: {
        channelId: {
            channelId: Integer
            channelName: String
            ownerId: Integer
            messages: [
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                },
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                }
            ]
            notifications: {
                // Bonus: Do later
            }
        }
        channelId: {
            channelId: Integer
            channelName: String
            ownerId: Integer
            messages: [
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                },
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                }
            ]
            notifications: {
                // Bonus: Do later
            }
        }
    }
    currentChannel: {
        channelId: {
            channelId: Integer
            channelName: String
            ownerId: Integer
            messages: [
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                },
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                }
            ]
            notifications: {
                // Bonus: Do later
            }
        }
    }
    dmr: {
        dmrId: {
            dmrId: Integer
            dmrName: Array
            dmrUsers: {
                dmrUserId: {
                    user: {
                        id: Integer
                        userName: String
                        email: String
                        firstName: String
                        lastName: String
                    }
                }
                dmrUserId: {
                    user: {
                        id: Integer
                        userName: String
                        email: String
                        firstName: String
                        lastName: String
                    }
                }
            }
            messages: [
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                },
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                }
            ]
            notifications: {
                // Bonus: Do later
            }
        }
    }
    currentDmr: {
        dmrId: {
            dmrId: Integer
            dmrName: Array
            dmrUsers: {
                dmrUserId: {
                    user: {
                        id: Integer
                        userName: String
                        email: String
                        firstName: String
                        lastName: String
                    }
                }
                dmrUserId: {
                    user: {
                        id: Integer
                        userName: String
                        email: String
                        firstName: String
                        lastName: String
                    }
                }
            }
            ownerId: Integer
            messages: [
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                },
                messageId: {
                    messageId: Integer
                    message: String
                    senderId: Integer
                    channelId: Integer
                    dmrId: Integer
                    created_at: Date
                }
            ]
            notifications: {
                // Bonus: Do later
            }
        }
    }
    notifications: {
        // Bonus: Do later
    }
}

// Logout
state: {
    session: {}
    channels: {}
    currentChannel: {}
    dmr: {}
    currentDmr: {}
    notifications: {
        // Bonus: Do later
    }
}


// Direct Message Conversation Created
state: {
    session: {
        user: {
            id: Integer
            userName: String
            email: String
            firstName: String
            lastName: String
        }
        users: {
            userId: {
                id: Integer
                userName: String
                email: String
                firstName: String
                lastName: String
            }
            userId: {
                id: Integer
                userName: String
                email: String
                firstName: String
                lastName: String
            }
        }
    }
    dmrId: {
        dmrId: Integer
        dmrName: Array
        dmrUsers: {
            dmrUserId: {
                user: {
                    id: Integer
                    userName: String
                    email: String
                    firstName: String
                    lastName: String
                }
            }
            dmrUserId: {
                user: {
                    id: Integer
                    userName: String
                    email: String
                    firstName: String
                    lastName: String
                }
            }
        }
        messages: [
            messageId: {
                messageId: Integer
                message: String
                senderId: Integer
                channelId: Integer
                dmrId: Integer
                created_at: Date
            },
            messageId: {
                messageId: Integer
                message: String
                senderId: Integer
                channelId: Integer
                dmrId: Integer
                created_at: Date
            }
        ]
        notifications: {
            // Bonus: Do later
        }
    }
}


// Channel Created
state: {
    session: {
        user: {
            id: Integer
            userName: String
            email: String
            firstName: String
            lastName: String
        }
    }
    channelId: {
        channelId: Integer
        channelName: String
        ownerId: Integer
        users: {
            userId: {
                id: Integer
                userName: String
                email: String
                firstName: String
                lastName: String
            }
            userId: {
                id: Integer
                userName: String
                email: String
                firstName: String
                lastName: String
            }
        }
        messages: [
            messageId: {
                messageId: Integer
                message: String
                senderId: Integer
                channelId: Integer
                dmrId: Integer
                created_at: Date
            },
            messageId: {
                messageId: Integer
                message: String
                senderId: Integer
                channelId: Integer
                dmrId: Integer
                created_at: Date
            }
        ]
    }
}


// Live Chat Session Created -- Bonus, do later
state: {
    user: {
        id: Integer
        userName: String
        email: String
        firstName: String
        lastName: String
    }
    receiver: {
        id: Integer
        userName: String
    }
    chatSession: {
        id: Integer
        messages: [
            messageId: {
                messageId: Integer
                message: String
                senderId: Integer
                channelId: Integer
                dmrId: Integer
                created_at: Date
            },
            messageId: {
                messageId: Integer
                message: String
                senderId: Integer
                channelId: Integer
                dmrId: Integer
                created_at: Date
            }
        ]
        created_at: Date
    }
}
