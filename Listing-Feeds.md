## Feed Access

The listings feed can only be access by API partners who have been assigned an API key by Goldstar. If you are a partner and wish to access the Goldstar listing feed but do not already have an API key, please send us a request for one. If you have an API key already, you may access the feed by going to the following url

    https://www.goldstar.com/api/listings.xml?api_key=<your-key>

A JSON format is also available.

This feed is not intended to be used in realtime or by your individual users. We recommend that you request the feed no more than once every 15 minutes.

## Feed Parameters

By accessing the feed you will be given a list of event listings available for your use. These results can be tailored to your needs by passing other parameters into the url. The following are different methods of filtering your results:

* `territory_id` scopes the results to specific territories (e.g. Los Angeles).
* `postal_code` An alternative to our internal territory_id. We'll look up the postal_code's territory_id and scope based on that.
* `category_id` scopes the results to specific categories. You can get multiple categories in one call. For example to retrieve categories 4 & 6, the syntax would be `=category_id[]=4&category_id[]=6`.
* `not_category_id` scopes the results to exclude specific categories.
* `from_date` and `to_date` will scope your results to events with shows/performances on the specified date or in the range.
* `limit` will reduce the number of results returned. Since the results are sorted by popularity, this will give you the x most popular listings.
* `page` and `per_page` can be used together to paginate the feed.

## Feed Format

The format of the feed is mostly self-explanatory. The Object IDs, Links URLs and Image URLs warrant more explanation.

### Object IDs

Looking at the feed, you'll notice that Venues, Events and Categories have id attributes. These are our internal ids for these objects. You can use these ids or map them to your own ids. The feed contains every event (that meets the filters provided) in its current state and will change, go away, and possibly come back over time as show dates are added and expire. By tracking the ids, you can update the content on your site as the new dates or prices are added to existing events. Venue records change occasionally and you may want to update those too. *We strongly recommend that you update each event and venue every time that you access the feed to keep your data up to date. If an event no longer appears in the feed, that means it is no longer available on Goldstar.*

### Links URLs

The URLs for each event are specific to your API key and may have tracking parameters. Please do not remove these.

### Image URLs

Image URLs in the feed will link to a full-size image (largest we have). You may download this and resize, crop or thumbnail as necessary. You may also add parameters to the image's URLs to have us resize or crop it using our Images API.

### Time Note

The time_note for each event_date is a string and does not easily translate into an the ISO8601 format. For example, the time_note might be “All Day” or “Every thirty minutes between Noon and 2pm” or even something like “Various Times” which means that each specific offer as a time (like spa reservations). If you need a specific time; in most cases, it is safe to to simply parse out the first time in the string and use that.

The end time is unknown to us for most of our events.

### Example XML

    <?xml version="1.0" encoding="UTF-8"?>
    <listings>
      <event id="37785">
        <title_as_text>Teatro ZinZanni Matinee Show</title_as_text>
        <title_as_html>Teatro ZinZanni Matinee Show</title_as_html>
        <headline_as_text>Teatro ZinZanni Sunday Matinee -- An Abbreviated Version of the Evening Show with Gourmet Meal</headline_as_text>
        <headline_as_html>Teatro ZinZanni Sunday Matinee -- An Abbreviated Version of the Evening Show with Gourmet Meal</headline_as_html>
        <summary_as_text>Set along San Francisco's historic waterfront, Teatro ZinZanni now offers a Sunday matinee, an abbreviated version of the evening show. The performance offers up a bewitching European cabaret, cirque, divas and madmen, spectacle and sensuality with live music and a gourmet four-course meal. Since its San Francisco debut in 2000, Teatro ZinZanni has become a Bay Area entertainment institution.</summary_as_text>
        <summary_as_html>Set along San Francisco's historic waterfront, Teatro ZinZanni now offers a Sunday matinee, an abbreviated version of the evening show. The performance offers up a bewitching European cabaret, cirque, divas and madmen, spectacle and sensuality with live music and a gourmet four-course meal. Since its San Francisco debut in 2000, Teatro ZinZanni has become a Bay Area entertainment institution.</summary_as_html>
        <upcoming_dates>
          <event_date id="386189">
            <date>2010-11-27</date>
            <time_note>Noon</time_note>
          </event_date>
        </upcoming_dates>
        <our_price_range>$71.00</our_price_range>
        <full_price_range>$114.50</full_price_range>
        <image>http://images.goldstar.com/gse_media/110/6/tzsf-matinee-071210.jpg</image>
        <link>http://www.goldstar.com/events/san-francisco-ca/teatro-zinzanni-matinee-show</link>
        <category_list>
          <category id="2">Performing Arts</category>
          <category id="5">Unique Ideas</category>
        </category_list>
        <browsable_series>
        </browsable_series>
        <venue id="2021">
          <name>Teatro ZinZanni</name>
          <address>
            <street_address>29 Pier</street_address>
            <extended_address></extended_address>
            <locality>San Francisco</locality>
            <region>CA</region>
            <postal_code>94111</postal_code>
            <country_name>United States</country_name>
          </address>
          <link>http://www.goldstar.com/venues/san-francisco-ca/teatro-zinzanni</link>
          <image>http://images.goldstar.com/gse_media/107/2/802835sf_tent_interior.jpg</image>
          <geocode_latitude>37.874025</geocode_latitude>
          <geocode_longitude>-122.505159</geocode_longitude>
          <phone>415-438-2668</phone>
          <capacity></capacity>
        </venue>
      </event>
    </listings>


## Expiration Times

New dates and offers are constantly being added to Goldstar. The listings in the feed are for all events currently on sale. If an event_date or an event is removed from the feed, it has expired.

## Inventory Quantities

Goldstar does not currently disclose inventory quantities.


[[Home]]