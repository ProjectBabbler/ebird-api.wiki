There are a number of gaps and errors in the 
[official documentation](https://documenter.getpostman.com/view/664302/S1ENwy59?version=latest#intro) 
for the eBird API. Each of the API end-points are presented here in the same 
order as in the official documentation. For each end-point there is a list
of the things that need to be improved in the documentation. Occasionally
there is, what appears to be, an actual error in the API. However these are
treated as documentation issues since only the API developers can really 
know for sure.

The shell and python scripts, that demonstrate the various issues listed 
below, assume you have the following environment variables set:

```sh
export EBIRD_API_KEY=gnjeo3253ne
export EBIRD_COUNTRY=PT
export EBIRD_REGION1=PT-11
export EBIRD_REGION2=PT-12
export EBIRD_REGION2=PT-13
export EBIRD_HOTSPOT=L1552824
```  

That way you can simply cut and paste the commands into your (bash) shell or 
python session (ipython works best for this) with needing to make any changes.

The API key is just random characters. You will need to [apply](https://ebird.org/api/keygen) 
to get your own. The variables for country and regions are just added as a
convenience in case you want to change them to areas you know.

Each of the end-points are considered in isolation. Many of the issues are 
shared by several end-points, e.g. the locale query parameter for all the
data/obs end-points. It's tedious to have to present the same problem 
repeatedly bit for a given end-point there is an explicit list of issues 
that should be fixed. That's much easier to deal with.

Eventually we hope that all the issues raised here will be used to fix the 
documentation and this page can be honourably retired ;)

## Index

### data/obs

* [GET Recent observations in a region](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-observations-in-a-region)
* [GET Recent notable observations in a region](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-notable-observations-in-a-region)
* [GET Recent observations of a species in a region](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-observations-of-a-species-in-a-region)
* [GET Recent nearby observations](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-nearby-observations)
* [GET Recent nearby observations of a species](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-nearby-observations-of-a-species)
* [GET Nearest observations of a species](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-nearest-observations-of-a-species)
* [GET Recent nearby notable observations](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-nearby-notable-observations)
* [GET Historical observations on a date](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-historical-observations-on-a-date)

### product

* [GET Top 100](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-top-100)
* [GET Checklist feed on a date](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-checklist-feed-on-a-date)
* [GET Recent checklists feed](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-recent-checklists-feed)
* [GET Region statistics on a date](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-region-statistics-on-a-date)
* [GET View Checklist (BETA)](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#view-checkist-\(beta\))

### ref/geo

* [GET Adjacent Regions](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-adjacent-regions)

### ref/hotspot

* [GET Hotspots in a region](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-hotspots-in-a-region)
* [GET Nearby hotspots](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-nearby-hotposts)

### ref/taxonomy

* [GET taxonomy](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-taxonomy)
* [GET Taxonomic forms](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-taxomonic-forms)
* [GET Taxonomy versions](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-taxonomy-versions)
* [GET Taxonomic groups](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-taxomonic-groups)

### ref/region

* [GET Hotspot info](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-hotspot-info)
* [GET Region info](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-region-info)
* [GET Sub Region list](https://github.com/ProjectBabbler/ebird-api/wiki/Errata-for-the-official-eBird-API-documentation#get-sub-region-list)

## data/obs 

### GET Recent observations in a region

1. Supports locale but not mentioned in documentation.

   It looks like only the first two letters of a locale are considered. For
   example giving an invalid locale, fr_XX still returns the species common
   names in French:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent?locale=fr_XX --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   It is not clear if the first two letters are used for any locale or only 
   when the the full locale is not supported.

2. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent?r=${EBIRD_HOTSPOT} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   You can also add a list of regions or even countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent?r=${EBIRD_REGION2},${EBIRD_REGION3} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   NOTE: If the r parameter is given, the code in the url is ignored.

3. The response format is JSON but this is not mentioned. The example shows JSON
   data returned but since other API calls support JSON or CSV it is probably
   worth explicitly saying only JSON is returned.

4. The 'detail' query parameter is supported but not documented. Records can be
   returned in either 'simple' or 'full' form.

5. You cannot mix codes of different "levels",

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_COUNTRY}/recent?r=${EBIRD_COUNTRY},${EBIRD_REGION1} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   returns an error. This is not documented.

6. The documentation states that up to 10 locations can be specified. The API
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

   ```sh
   ['PT-01', 'PT-02', 'PT-03', 'PT-04', 'PT-05', 
    'PT-06', 'PT-07', 'PT-08', 'PT-09', 'PT-10',
    'PT-11', 'PT-12', 'PT-13', 'PT-14', 'PT-15', 
    'PT-16', 'PT-17', 'PT-18', 'PT-20']
   ```
   Notice that there is no 'PT-19' since there is no region with that
   code. That brings up to the next issue:

7. Invalid region codes are ignored.

   If there is no region with a given code an empty list is returned.

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT-19/recent --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

### GET Recent notable observations in a region

1. Supports locale but not mentioned in documentation.

2. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent/notable?r=${EBIRD_HOTSPOT} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   You can also add a list of regions or countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent/notable?r=${EBIRD_REGION2},${EBIRD_REGION3} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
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
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_COUNTRY}/recent/notable?r=${EBIRD_COUNTRY},${EBIRD_REGION1} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   returns an error. This is not documented.

7. The documentation states that up to 10 locations can be specified. The API
   calls work just fine with more than 10 locations.

### GET Recent observations of a species in a region

1. Supports locale but not mentioned in documentation.

2. States r (location) code can ONLY be used if the code the URL is also a
   location code. This is not correct. The following API call works

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent/houspa?r=${EBIRD_HOTSPOT} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

   You can also add a list of regions or countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/recent/houspa?r=${EBIRD_REGION2},${EBIRD_REGION3} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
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
   curl --location --request GET https://ebird.org/ws2.0/data/obs/PT/recent/houspa?r=${EBIRD_COUNTRY},${EBIRD_REGION1} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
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
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/historic/2019/05/26?r=${EBIRD_HOTSPOT} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   You can also add a list of regions or even countries

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/data/obs/${EBIRD_REGION1}/historic/2019/05/26?r=${EBIRD_REGION2},${EBIRD_REGION3} --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
   If the r parameter is given the code in the url is ignored.

2. If the region code or location code does not match an existing value then it
   is ignored. No error is reported.

3. The query parameter locale, for selecting which language the species common
   name will be returned in is not documented.

## product

### GET Top 100

1. The earliest date listed is 1800 however you can use any year from 1
   onwards and the results will be an empty list. Dates in the future
   are also allowed. In this case an empty array is returned.

   Months and days do have to be correct, including leap years.

### GET Checklist feed on a date

1. The earliest date listed is 1800 however you can use any year from 1
   onwards and the results will be an empty list. Dates in the future
   are also allowed.

   Months and days do have to be correct, including leap years.

### GET Recent checklists feed

1. The region code may be country, subnational1, subnational2 or location 
   but this is not mentioned.
   
2. There is no definition of "recent". How many days? 30?

### GET Region statistics on a date

1. Years earlier than 1800 are supported but not results are returned:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/product/stats/${EBIRD_HOTSPOT}/1000/05/31 --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   The year can be any after 1, including years in the future.
   
   Months and days do have to be correct, including leap years.

### GET View Checklist (BETA)

No issues found.

## ref/geo

### GET Adjacent Regions

1. The regionCode parameter can also be a country:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/ref/adjacent/${EBIRD_COUNTRY} --head "X-eBirdApiToken: ${EBIRD_API_KEY}"

   ```

## ref/hotspot

### GET Hotspots in a region

1. Error in the way back is documented.

   The documentation states:

   back (14) [1-30] - the number of days back to look for observations; all
   nearby hotspots are returned if this parameter is not present

   The (14) indicates the default value is 14 (day) - the notation used for all
   other API calls. The description clearly contradicts this however.
   
2. The regionCode can also be a location:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/ref/hotspot/PT-11" --header "X-eBirdApiToken: s46vrls4eibf"

   ```

### GET Nearby hotspots

1. Error in the way back is documented.

   The documentation states:

   back (14) [1-30] - the number of days back to look for observations; all
   nearby hotspots are returned if this parameter is not present

   The (14) indicates the default value is 14 (day) - the notation used for all
   other API calls. The description clearly contradicts this however.
   
2. The dist parameter is reported as having a maximum value of 50 but when dist=1000
   is submitted the error message reports a maximum  value of 500.
   
   ```sh
   curl --location --request GET "https://ebird.org/ws2.0/ref/hotspot/geo?lat=38.76&lng=-9.09&dist=1000" --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```

## ref/taxonomy

### GET taxonomy

1. species and cat query parameters cannot be used together, cat overrides
   species so you cannot use:

   ```sh
   curl --location --request GET https://ebird.org/ws2.0/ref/taxonomy/ebird?cat=species&species=horlar --header "X-eBirdApiToken: ${EBIRD_API_KEY}"
   ```
   
2. If a locale is not recognised then English is returned. No error is reported.
 
3. As reported elsewhere only the first two letters of a locale are used. Submitting
   fr_XX still returns species with common names in French.
   
4. You can give any number for the taxonomy version and no error is reported. For CSV 
   format data the header row is returned but no records:
   
   ```bash
   curl --location --request GET "https://ebird.org/ws2.0/ref/taxonomy/ebird?version=100000000" --header "X-eBirdApiToken: ${EBIRD_API_KEY}"

   ```

### GET Taxonomic forms

1. The taxonomy API call returns 6-letter codes but this is not mentioned. There
   should be a link to the set of 6-letter species codes.

2. If a code is not recognised or not 6 letters then it is returned as a result,
   giving the impression it was a valid species code.

   ```sh
   curl --location --request GET "https://ebird.org/ws2.0/ref/taxon/forms/xxx"  --header "X-eBirdApiToken: ${EBIRD_API_KEY}"

   ```
   Returns, `["xxx"]`. No error is indicated.
   

### GET Taxonomy versions

1. The Accept header is not needed, data is always returned as JSON.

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
   
2. It looks like only the first two letters of a locale are considered. For
   example giving an invalid locale, fr_XX still returns the species common
   names in French:
   
   ```sh
   curl --location --request GET https://ebird.org/ws2.0/ref/sppgroup/ebird?groupNameLocale=fr_XX --header "X-eBirdApiToken:${EBIRD_API_KEY}"
 
   ```

3. The results are always returned in JSON format. It might be worth stating that 
   explicitly since other API calls return data in CSV format. 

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
   usually an empty result e.g. a list.
   
3. Data is returned only in JSON format. The documentation should state this.

### GET Region info

1. This API call words for any country, subnational1, subnational2 or location code.
   It also works for if you use 'world' or a private location. The documentation 
   should say this explicitly.
   
2. If you specify the region as 'world', a country or a location then the regionNameFormat
   query parameter always returns the same result regardless of the the value (full, detailed,
   etc.). This should be documented.
   
3. If an invalid value for the regionNameFormat query parameter is given then an HTTP BAD 
   REQUEST (400) error is returned. All errors should be documented, particularly since other 
   requests simply return an "empty" result if an invalid value is passed.
   
4. For the delimiter used to separate the parts of the region hierarchy it does not appear
   to be possible to send the default value (a comma followed by a space) in the request:
   
   ```sh
   curl --location --request GET "https://ebird.org/ws2.0/ref/region/info/${EBIRD_REGION1}?regionNameFormat=detailed&delim=,%20" --header "X-eBirdApiToken: s46vrls4eibf"
   ```

   The space is simply ignored, even if the order of the query parameters is changed. 
   Bringing this point up is being rather picky but it illustrates that the query 
   parameter may have limited use.
   
5. The results are always returned in JSON format. It might be worth stating that 
   explicitly since other API calls return data in CSV format. 
   
### GET Sub Region list


1. Not all combinations of regionType and parentRegionCode are valid.

   Valid combinations (regionType, parentRegionCode)
   ```
   country, world
   subnational1, <county code>
   subnational2, <county code>
   subnational2, <subnational1 code>
   ```
   For other combinations the result is either an empty list:
   ```
   subnational1, world
   ```
   or an error:
   ```
   subnational1, <subnational1 code>
   ```
   This behaviour should be documented and for consistency either an empty list OR an
   error should be returned for ALL invalid cases.
   
2. The URL showing the parameters is inaccurate:

   ```
   https://ebird.org/ws2.0/ref/region/list/{{regionType}}/{{parentRegionCode}}.json
   ``` 
   Should be:
   ```
   https://ebird.org/ws2.0/ref/region/list/{{regionType}}/{{parentRegionCode}}.{{fmt}}
   ``` 
   In which case the documentation for the URL Parameters should be:
   ```
   fmt (json) [json|csv] - optional suffix to specify result content type
   ```
