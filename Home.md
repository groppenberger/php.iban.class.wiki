## Google Analytics Events:

Once the Player is loaded:

    ga('send', {
        hitType: 'event',
        eventCategory: 'Video',
        eventAction: 'Player Load',
        eventLabel: 'Watch4'
    });


Video Start:

    ga('send', {
        hitType: 'event',
        eventCategory: 'Player',
        eventAction: 'Video Start',
        eventLabel: 'VideoStart'
    });


Video Ended:

    ga('send', {
        hitType: 'event',
        eventCategory: 'Player',
        eventAction: 'Video End',
        eventLabel: 'VideoEnd'
    });


Ad Found:

    ga('send', {
        hitType: 'event',
        eventCategory: 'Player',
        eventAction: 'Ad Found',
        eventLabel: 'AdFound'
    });


Ad Started:

        ga('send', {
            hitType: 'event',
            eventCategory: 'Player',
            eventAction: 'Ad Started',
            eventLabel: 'AdStarted'
        });


Ad Started (for Midrolls):

    ga('send', {
        hitType: 'event',
        eventCategory: 'Midroll_Test',
        eventAction: 'adStart_Midroll',
        eventLabel: 'adStart_Midroll'
        });


Ad Slot Ended:

    ga('send', {
        hitType: 'event',
        eventCategory: 'Player',
        eventAction: 'Ad Ended',
        eventLabel: 'AdEnded'
    });

No Ads Played:

    ga('send', {
                hitType: 'event',
                eventCategory: 'Player',
                eventAction: 'No Ad Played',
                eventLabel: 'NoAd'
            });



## Watch4 Cloud Tracking:

Available Events:
- adStart, adEnd, videoStart, videoEnd, Ready

Integration with Javascript:

    class w4 {
        event(category,video_id, value = '') {

            var img = document.createElement('img');

            var player_id = "12"; // 12 for Roku, 13 = Lighing App
            var platform = "mobile/roku"; // Please adjust

            img.src = 'https://tracking.watch4.com/'+category+'?country=&video_id='+video_id+'&player_id='+player_id+'&platform='+platform+'&value='+value;
            document.getElementById('body').appendChild(img);
        }
    }

    const _w4_ = new w4();


Call Example:

    w4("adStart","xJdheK");


