
State Shape


{
    entities: {
        users: {
            ```1: {
                id: ```1,
                username: 'nimbus',
                email: 'goku@kamehouse.com',
                first_name: 'Goku',
                last_name: 'Son'
            }
            ```2: {
                id: ```2,
                username: 'Superman',
                email: 'clark@dailyplanet.net',
                first_name: 'Clark',
                last_name: 'Kent'               
            }
        }
        listings: {
            ```1: {
                id: ```1,
                name: 'Captain Ginyus Space Capsule',
                description: 'capsule pod',
                host_id: ```1,
                location_coordinate: ```[100, 200],
                country: 'New Zealand',
                area: 'Queenstown',
                price: ```$350,
                capacity: ```1,
                checkin: 2/25/20,
                checkout: 2/27/20,
                lodging_type: 'capsule',
                cancellation_policy: 'deadly',
                on_arrival: 'check in with Captain Ginyu at ph# 911',
                minimum_nights: ```1

            }
            ```2: {
                id: ```2,
                name: 'Fortress of Solitude',
                description: 'ice castle',
                host_id: ```2,
                location_coordinate: [100, 200],
                country: 'North Pole',
                area: 'north...',
                price: '$3500',
                capacity: ```500,
                checkin: 3/25/20,
                checkout: 3/30/20,
                lodging_type: 'castle',
                cancellation_policy: 'strict',
                on_arrival: 'key under doormat',
                minimum_nights: ```3

            }
        }

        amenities: {
            ```1: {
                id: ```1,
                pets: ```false,
                toilets: ```false,
                showers: ```false,
                wi-fi: ```false,
                water: ```false,
                electricity: ```true,
                lighting: ```true,
                phone_coverage: ```false,
                bedding: ```true,
                campfire: ```false,
                ADA_access: ```true,
                cooking: ```false,
                laundry: ```false,
                listing_id: ```1,
                parking: ```true,
                foraging: ```true
            }
            ```2: {
                id: ```2,
                pets: ```false,
                toilets: ```false,
                showers: ```false,
                wi-fi: ```false,
                water: ```false,
                electricity: ```true,
                lighting: ```true,
                phone_coverage: ```false,
                bedding: ```true,
                campfire: ```false,
                ADA_access: ```true,
                cooking: ```false,
                laundry: ```false,
                listing_id: ```2,
                parking: ```true,
                foraging: ```true
            }
        }

        Activities: {
            ```1: {
                id: ```1,
                star_gazing: ```true,
                hiking: ```true,
                rock_climbing: ```true,
                wild_life_watching: ```true,
                biking: ```true,
                hunting: ```true,
                backpacking: ```true,
                surfing: ```false,
                horseback_riding: ```false,
                listing_id: ```1,
                snow_sports: ```false

            }
            ```2: {
                id: ```2,
                star_gazing: ```true,
                hiking: ```true,
                rock_climbing: ```false,
                wild_life_watching: ```true,
                biking: ```true,
                hunting: ```false,
                backpacking: ```true,
                surfing: ```false,
                horseback_riding: ```false,
                listing_id: ```2,
                snow_sports: ```false

            }
        }

        photos: {
            ```1: {
                id: ```1,
                listing_id: ```1
            }
            ```2: {
                id: ```2,
                listing_id: ```2
            }
        }

        reviews: {
            ```1: {
                id: ```1,
                author_id: ```1,
                listing_id: ```1,
                title: 'doesn''t fly anymore',
                body: 'no food',
                recommended: ```false
            }
            ```2: {
                id: ```2,
                author_id: ```2,
                listing_id: ```2,
                title: 'ultimate solitude',
                body: 'nobody for miles',
                recommended: ```true
            }
        }

        bookings: {
            ```1: {
                id: ```1,
                listing_id: ```1,
                user_id: ```1,
                checkin: ```2 / 25 / 20,
                checkout: ```2 / 27 / 20,
                number_of_guests: ```1
            }
            ```2: {
                id: ```2,
                listing_id: ```2,
                user_id: ```2,
                checkin: ```3 / 25 / 20,
                checkout: ```3 / 30 / 20,
                number_of_guests: ```1
            }
        }

    }
}