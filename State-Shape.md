 {

    entities: {

        listings: {
            1: {
                id:1,
                Title: Red tutu dress,
                Description: "Beautiful one shoulder red tutu dress with a really full skirt 
                Price: 49,
                imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/red-dress-967334_960_720.jpg",
                tags: [1,2],
                reviews:[1]
            },
            2: {
                id:2,
                Title: Felt Macaw Wings,
                Description: "Handmade colorful Macaw Wings made with three layers of Felt
                             sewn together in a dazzling array of bright colors",
                Price: 25 ,
                imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/birdwings.jpg",
                tags: [1,3,4,5] ,
                reviews: [1]            
            }
        },

        users: { 
            1: {
                id:1,
                Name: "Jennifer Wren",
                Address: "510 Willow Ln, Newark, CA 95051",
                Subcribes: True,
I               IsOwner: False,
                authored_reviews: [1],
                transactions: [1]
            }
            2: {
                id:2,
                Name: "Andrea Conelly",
                Address: "2 Ceaser Dr, Bloomfield, IA 52537",
                Subscribes: False,
                IsOwner: False,
                authored_reviews: [],
                transactions: []
            }
        },
        transactions {
            1: {
                id:2,
                Amount: $72,
                user_id: 1
            }
            
        },
        reviews {
            1: {
                id: 1,
                listing_id: 2,
                user_id: 1,
                transaction_id: 1
            }
        }
        tags {
            1: {
                id: 1,
                name: red
            }
            2:{
                id:2,
                name: dress
            }
            3: {
                id: 3,
                name: accessory
            }
            4: {
                id: 4,
                name: wings
            }
            5: {
                id: 5,
                name: macaw
            }
        }
        listingtags {
            1: {
                id:1,
                listing_id: 1,
                tag_id:1
            }
            2: {
                id:2
                listing_id: 2,
                tag_id:1
            }
            3: {
                id:3,
                listing_id:2,
                tag_id:3
            }
        }
    }
}