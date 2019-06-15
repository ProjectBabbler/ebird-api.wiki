There are a number of gaps and errors in the 
[official documentation](https://documenter.getpostman.com/view/664302/S1ENwy59?version=latest#intro) 
for the eBird API.

The example cURL commands all assume you have an API Key (it's easy to [apply](https://ebird.org/api/keygen)) 
and you have set it as an environment variable in your shell, e.g 

```bash
export EBIRD_API_KEY=gnjeo3253ne
```
That way you can just cut and paste the commands here with no modification.
For some API end-points python scripts to illustrate the more complex situations.
The use the ebird-api however the scripts are stand-alone and can be run either
by saving them to a file or pasting them into a python shell.

Eventually we hope that all the issues raised here will be used to fix the 
documentation and this page can be honourably retired ;) 

## data/obs 

### GET Recent observations in a region

1. Supports locale but not mentioned in documentation.

   It looks like only the first two letters of a locale are considered. For
   example giving an invalid locale, fr_XX still returns the species common
   names in French:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent?locale=fr_XX --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   It is not clear if the first two letters are used for any locale or only 
   when the the full locale is not supported.

2. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent?r=L1552824 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   You can also add a list of regions or even countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent?r=PT-01,PT-02 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
     
   If the r parameter is given, the code in the url is ignored.

3. If the region code or location code does not match an existing value then it
   is ignored. No error is reported.

4. The response format is JSON but this is not mentioned. The example shows JSON
   data returned but since other API calls support JSON or CSV it is probably
   worth explicitly saying only JSON is returned.

5. The 'detail' query parameter is supported but not documented. Records can be
   returned in either 'simple' or 'full' form.

6. You cannot mix codes of different "levels",

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT/recent?r=PT,PT-2 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   returns an error. This is not documented.

7. The documentation states that up to 10 locations can be specified. The API
   calls work just fine with more than 10 locations.

   ```python
   import os

   from ebird.api import get_observations, get_hotspot

   key = os.environ['EBIRD_API_KEY']

   # Generate the codes for the first 20 subnational regions  of Portgual
   regions = ['PT-%02d' % code for code in range(1, 21)]

   records = get_observations(key, regions, back=30, detail='full')

   locations = set()
   found = set()

   # Get the list of location ids from the records
   # Skip locations that are private.

   for record in records:
       if not record['locationPrivate']:
           locations.add(record['locId'])

   # Get the details of each location and extract the 
   # subnational1 region codes

   for location in locations:
       info = get_hotspot(key, location)
       found.add(info['subnational1Code'])

   print(sorted(found))
   ```
   This scripts takes a long time to run since we are fetching all 
   observations for almost the entire country. When the results 
   are printed we get the following:

   ```python
   ['PT-01', 'PT-02', 'PT-03', 'PT-04', 'PT-05', 
    'PT-06', 'PT-07', 'PT-08', 'PT-09', 'PT-10',
    'PT-11', 'PT-12', 'PT-13', 'PT-14', 'PT-15', 
    'PT-16', 'PT-17', 'PT-18', 'PT-20']
   ```
   Notice that there is no 'PT-19' since there is no region with that
   code. That brings up to the next issue:

8. Invalid region codes are ignored.

   If there is no region with a given code an empty list is returned.

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-19/recent --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

### GET Recent notable observations in a region

1. Supports locale but not mentioned in documentation.

2. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent/notable?r=L1552824 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   You can also add a list of regions or countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent/notable?r=PT-01,PT-02 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
 
   If the r parameter is given the code in the url is ignored.

3. If the region code or location code does not match an existing value then it
   is ignored. No error is reported, unless it does not match the pattern,
   e.g. using a country code of P returns an error but ZZ does not.

4. The response format is JSON but this is not mentioned. The example shows JSON
   data returned but since other API calls support JSON or CSV it is probably
   worth explicitly saying only JSON is returned.

5. The 'detail' query parameter is supported but not documented. Records can be
   returned in either 'simple' or 'full' form.

6. You cannot mix codes of different "levels",

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT/recent/notable?r=PT,PT-2 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   returns an error. This is not documented.

7. The documentation states that up to 10 locations can be specified. The API
   calls work just fine with more than 10 locations.

### GET Recent observations of a species in a region

1. Supports locale but not mentioned in documentation.

2. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent/houspa?r=L1552824 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   You can also add a list of regions or countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/recent/houspa?r=PT-01,PT-02 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   If the r parameter is given the code in the url is ignored.

3. If the region code or location code does not match an existing value then it
   is ignored. No error is reported, unless it does not match the pattern,
   e.g. using a country code of P returns an error but ZZ does not.

4. The response format is JSON but this is not mentioned. The example shows JSON
   data returned but since other API calls support JSON or CSV it is probably
   worth explicitly saying only JSON is returned.

5. The 'detail' query parameter is supported but not documented. Records can be
   returned in either 'simple' or 'full' form.

6. You cannot mix codes of different "levels",

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT/recent/houspa?r=PT,PT-2 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   returns an error. This is not documented.

7. The documentation states that up to 10 locations can be specified. The API
   call works just fine with more than 10 locations.

8. The API call DOES support the cat query parameter but it is not documented.

### GET Recent nearby observations

### GET Recent nearby observations of a species

1. The sppLocale query parameter used to select the species common name is not documented.

2. Records are returned with most recent first. Not mentioned in documentation.

3. The cat query parameter is not documented.

### GET Nearest observations of a species

1. It is not clear what difference, if any, there is between this API call and
   GET recent nearby observations of a species.

2. The dist parameter does not appear to be respected. The following request:

   ```sh
   curl --location --request GET "https://ebird.org/ws2.0/data/nearest/geo/recent/barswa?lat=38.76&lng=-9.09&back=1&dist=10" --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   Returns records from Spain, Canada, USA, Poland, etc. etc.

2. There is no support for returning records other than in English. The query
   parameters locale or sppLocale are not supported.

### GET Recent nearby notable observations

1. The locale parameter, used to select the species common name is not
   documented. Note that the query parameter is locale and not sppLocale which
   is used Get Nearby Observations

### GET Historical observations on a date

1. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/historic/2019/05/26?r=L1552824 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   You can also add a list of regions or even countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-11/historic/2019/05/26?r=PT-01,PT-02 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   If the r parameter is given the code in the url is ignored.

2. If the region code or location code does not match an existing value then it
   is ignored. No error is reported.

3. The query parameter locale, for selecting which language the species common
   name will be returned in is not documented.

## product

### GET Top 100

### GET Checklist feed on a date

1. The earliest date listed is 1800 however you can use any year from 0001
   onwards and the results will be an empty list.

### GET Recent checklists feed

1. The region code may be country, subnational1, subnational2 or location but this is not mentioned.

### GET Region statistics on a date

### GET View Checklist (BETA)

## ref/geo

### GET Adjacent Regions

## ref/hotspot

### GET Hotspots in a region

1. Error in the way back is documented.

   The documentation states:

   back (14) [1-30] - the number of days back to look for observations; all
   nearby hotspots are returned if this parameter is not present

   The (14) indicates the default value is 14 (day) - the notation used for all
   other API calls. The description clearly contradicts this however.

### GET Nearby hotspots

1. Error in the way back is documented.

   The documentation states:

   back (14) [1-30] - the number of days back to look for observations; all
   nearby hotspots are returned if this parameter is not present

   The (14) indicates the default value is 14 (day) - the notation used for all
   other API calls. The description clearly contradicts this however.

## ref/taxonomy

### Get taxonomy

1. species and cat query parameters cannot be used together, cat overrides
   species so you cannot use:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/ref/taxonomy/ebird?cat=species&species=horlar --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

### GET Taxonomic forms

1. The taxonomy API call returns 6-letter codes but this is not mentioned. There
   should be a link to the set of 6-letter species codes.

2. If a code is not recognised or not 6 letters then it is returned as a result,
   no error is reported.

### GET Taxonomy versions

1. The Accept header is not needed, data is always returned as JSON

### GET Taxonomic groups

1. The list of groupNameLocales is inaccurate. ALL the 
   [locales](http://help.ebird.org/customer/portal/articles/1596582) supported 
   by eBird can be used EXCEPT:
   
   * Croatian (hr)
   * Croatian (hr)
   * Faroese (fo)
   * Finnish (fi)
   * Haitian (ht_HT)
   * Hungarian (hu)
   * Indonesian (id)
   * Italian (it)
   * Japanese (ja)
   * Korean (ko)
   * Latvian (lv)
   * Lithuanian (lt)
   * Malayalam (ml)
   * Mongolian (mn)
   * Polish (pl)
   * Slovenian (sl)
   * Swedish (sv)
   * Ukrainian (uk)

   If the locale is not recognised or unsupported then results are returned in
   English. No error is reported.

## ref/region

### GET Hotspot info

1. There is no documentation for this API call apart from listing the API key
   header.

2. If you pass in the locId for a private location then an HTTP Gone (410) error
   is raised. This is not documented.

   ```sh
   curl -I --location --request GET https://ebird.org/ws2.0/ref/hotspot/info/L2635259 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   The -I argument reports any errors:
   ```sh
   HTTP/1.1 410 Gone
   Date: Sat, 15 Jun 2019 19:28:28 GMT
   Server: Apache
   Cache-Control: no-cache, no-store, max-age=0, must-revalidate
   Content-Length: 0
   Expires: 0
   Pragma: no-cache
   Vary: Accept-Encoding
   X-Content-Type-Options: nosniff
   X-Frame-Options: DENY
   X-Xss-Protection: 1; mode=block
   ```
   This contradicts the behaviour of other API requests where no information is returned
   usually an empty list.

### GET Region info

1. The region code could be more explicit: country, subnational1 or subnational2 code.

### GET Sub Region list
