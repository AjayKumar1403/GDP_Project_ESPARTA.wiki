> 1.	Artists: We shall use the artist.json file, with the sample contents:

[
    {
        "artistId": "avafarris88",
        "name": "Ava Farris",
        "email": "ava.farris@example.com",
        "password": "******",
        "profileInfo": "An emerging artist with deep interest in abstract art.",
        "artworks": [
            {
                "artworkId": "A1",
                "title": "Abstract Dreams",
                "description": "Vivid colors in an abstract composition",
                "price": 500.00,
                "genre": "Abstract",
                "imageUrl": "https://wallpapercave.com/w/wp10535018",
                "uploadDate": "2023-09-01"
            },
            {
                "artworkId": "A2",
                "title": "Flower",
                "description": "Cute flower",
                "price": 200.00,
                "genre": "Vibrant",
                "imageUrl": "https://wallpapercave.com/w/wp3530906",
                "uploadDate": "2023-10-15"
            }
        ]
    },
    {
        "artistId": "dureso",
        "name": "Jamie Wu",
        "email": "wu.jamie@example.com",
        "password": "******",
        "profileInfo": "A landscape artist.",
        "artworks": [
            {
                "artworkId": "A3",
                "title": "Scenary",
                "description": "Village scenery digital art wallpaper",
                "price": 1000.00,
                "genre": "Landscape",
                "imageUrl": "https://wallpapercave.com/w/wp7998901",
                "uploadDate": "2022-08-09"
            }
        ]
    },
    {
        "artistId": "paganjedi",
        "name": "Pagan Jedi",
        "email": "jedi.pagan@example.com",
        "password": "******",
        "profileInfo": "Artist with scienic views in focus.",
        "artworks": [
            {
                "artworkId": "A4",
                "title": "Lake and trees",
                "description": "Scenery painting wallpaper",
                "price": 1250.00,
                "genre": "Landscape",
                "imageUrl": "https://wallpapercave.com/w/wp11930665",
                "uploadDate": "2023-01-24"
            }
        ]
    },
    {
        "artistId": "welb25",
        "name": "Adam Zu",
        "email": "zu.adam@example.com",
        "password": "******",
        "profileInfo": "Yound and aspiring artist.",
        "artworks": [
            {
                "artworkId": "A5",
                "title": "Village",
                "description": "Aesthetic landscape",
                "price": 350.00,
                "genre": "Vibrant",
                "imageUrl": "https://wallpapercave.com/w/wp9817271",
                "uploadDate": "2023-02-28"
            }
        ]
    },
    {
        "artistId": "sumitjha",
        "name": "Sumit Jha",
        "email": "sumit.0923@example.com",
        "password": "******",
        "profileInfo": "An artist who loves the nature and scienic views.",
        "artworks": [
            {
                "artworkId": "A6",
                "title": "Green Hills",
                "description": "Landscape art",
                "price": 480.00,
                "genre": "Landscape",
                "imageUrl": "https://wallpapercave.com/w/wp7925391",
                "uploadDate": "2023-05-13"
            }
        ]
    }
]

> 2.	Artwork: We shall use the artwork.json file, with the sample contents:

[
    {
        "artistId": "avafarris88",
        "name": "Ava Farris",
        "email": "ava.farris@example.com",
        "password": "******",
        "image" : "img1",
        "artworks": [
            {
                "artworkId": "A1",
                "title": "Abstract Dreams",
                "description": "Vivid colors in an abstract composition",
                "price": 500.00,
                "genre": "Abstract",
                "imageUrl": "https://wallpapercave.com/w/wp10535018",
                "uploadDate": "2023-09-01"
            },
            {
                "artworkId": "A2",
                "title": "Flower",
                "description": "Cute flower",
                "price": 200.00,
                "genre": "Vibrant",
                "imageUrl": "https://wallpapercave.com/w/wp3530906",
                "uploadDate": "2023-10-15"
            }
        ]
    },
    {
        "artistId": "dureso",
        "name": "Jamie Wu",
        "email": "wu.jamie@example.com",
        "password": "******",
        "image" : "img2",
        "artworks": [
            {
                "artworkId": "A3",
                "title": "Scenary",
                "description": "Village scenery digital art wallpaper",
                "price": 1000.00,
                "genre": "Landscape",
                "imageUrl": "https://wallpapercave.com/w/wp7998901",
                "uploadDate": "2022-08-09"
            }
        ]
    },
    {
        "artistId": "paganjedi",
        "name": "Pagan Jedi",
        "email": "jedi.pagan@example.com",
        "password": "******",
        "image" : "img3",
        "artworks": [
            {
                "artworkId": "A4",
                "title": "Lake and trees",
                "description": "Scenery painting wallpaper",
                "price": 1250.00,
                "genre": "Landscape",
                "imageUrl": "https://wallpapercave.com/w/wp11930665",
                "uploadDate": "2023-01-24"
            }
        ]
    },
    {
        "artistId": "welb25",
        "name": "Adam Zu",
        "email": "zu.adam@example.com",
        "password": "******",
        "image" : "img4",
        "artworks": [
            {
                "artworkId": "A5",
                "title": "Village",
                "description": "Aesthetic landscape",
                "price": 350.00,
                "genre": "Vibrant",
                "imageUrl": "https://wallpapercave.com/w/wp9817271",
                "uploadDate": "2023-02-28"
            }
        ]
    },
    {
        "artistId": "sumitjha",
        "name": "Sumit Jha",
        "email": "sumit.0923@example.com",
        "password": "******",
		"image" : "img5",
        "artworks": [
            {
                "artworkId": "A6",
                "title": "Green Hills",
                "description": "Landscape art",
                "price": 480.00,
                "genre": "Landscape",
                "imageUrl": "https://wallpapercave.com/w/wp7925391",
                "uploadDate": "2023-05-13"
            }
        ]
    }
]





> 3.	Customers: We shall use the buyer.json file, with the sample contents:

[
    {
        "customerID": "789012",
        "name": "Shawn Mendes",
        "email": "mendes.shawn@example.com",
        "password": "******",
        "image" : "img1",
        "purchasedArtworks": [
            {
                "artworkId": "A1",
                "purchaseDate": "2023-09-03"
            },
            {
                "artworkId": "A4",
                "purchaseDate": "2023-01-26"
            }
        ]
    },
    {
        "customerID": "794356",
        "name": "Rohit Sharma",
        "email": "sharma.rohit@example.com",
        "password": "******",
        "image" : "img2",
        "purchasedArtworks": [
            {
                "artworkId": "A2",
                "purchaseDate": "2023-10-17"
            }
        ]
    },
    {
        "customerID": "193876",
        "name": "Virat Kohli",
        "email": "kohli.virat@example.com",
        "password": "******",
        "image" : "img3",
        "purchasedArtworks": [
            {
                "artworkId": "A3",
                "purchaseDate": "2022-08-11"
            }
        ]
    }
]


> 4.	Transactions: We shall use the transaction.json file, with the sample contents:

[
    {
        "transactionId": "T123",
        "customerID": "789012",
        "artworkId": "A1",
        "purchaseDate": "2023-09-03",
        "paymentDetails": {
            "cardNumber": "************1234",
            "expirationDate": "12/25",
            "cvv": "***"
        }
    },
    {
        "transactionId": "T001",
        "customerID": "794356",
        "artworkId": "A2",
        "purchaseDate": "2023-10-17",
        "paymentDetails": {
            "cardNumber": "************1008",
            "expirationDate": "05/27",
            "cvv": "***"
        }
    },
    {
        "transactionId": "T052",
        "customerID": "789012",
        "artworkId": "A4",
        "purchaseDate": "2023-01-26",
        "paymentDetails": {
            "cardNumber": "************3217",
            "expirationDate": "02/24",
            "cvv": "***"
        }
    },
    {
        "transactionId": "T024",
        "customerID": "193876",
        "artworkId": "A3",
        "purchaseDate": "2022-08-11",
        "paymentDetails": {
            "cardNumber": "************6382",
            "expirationDate": "08/26",
            "cvv": "***"
        }
    }
]

