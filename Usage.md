# Command line arguments:
## DOWNLOAD CONFIG - How files are downloaded

        -f --bulkfile <textfile.txt> : Bulk download from text file containing links
        
        -d --downloadpath <path> : REQUIRED - Set download path for single instance, must use '\' or '/'
        
        -c --chunksz <#> : Adjust download chunk size in bytes (Default is 64M)
        
        -t --threadct <#> : Change download thread count (default is 1, max is 3)
        
        -w --wait <#> : Delay between downloads in seconds (default is 0.25s)
        
        -b --track : Track artists which can updated later, not supported for discord.

> * How to set up [bulk file](https://github.com/Jeffchen54/KMP-Kemono-Downloader/wiki/Usage/_edit#bulk-file-download) for -f switch
> * Download file path is bugged, if -d is not the last switch, cannot end with '\\'
> * Files are downloaded in chunks at a time, higher chunk size speeds up downloads but uses more memory
> * Thread count boosts download speed significantly at the risk of rate limiting
> * -w switch may help with rate limiting
> * -b database is updated if and only if the program terminates successfully. 

## EXCLUSION - Exclusion of specific downloads

        -x --excludefile "txt, zip, ..., png" : Exclude files with listed extensions, NO '.'s
        
        -p --excludepost "keyword1, keyword2,..." : Keyword in excluded posts, not case sensitive
        
        -l --excludelink "keyword1, keyword2,..." : Keyword in excluded link, not case sensitive. Is for link plaintext, not its target
        
        -o --omitcomment : Do not download any post comments
        
        -m --omitcontent : Do not download any textual post contents
        
        -n --minsize : Minimum file size in bytes

> * There might be some links in post content which causes the program to halt, use --omitcontent if the program freezes
> * --minsize is helpful for skipping the cropped header that some posts have.

## DOWNLOAD FILE STRUCTURE - How to organize downloads

        -s --partialunpack : If a artist post is text only, do not create a dedicated directory for it, partially unpacks files
        
        -u --unpacked : Enable unpacked file organization, all works will not have their own folder, overrides partial unpack
        
        -e --hashname : Download server name instead of program defined naming scheme, may lead to issues if Kemono does not store links correctly. Not supported for Discord
        
        -v --unzip : Enables unzipping of files automatically, requires 7z and setup to be done correctly

> * Default download structure is that each work will be placed in their own dedicated directory, even if there is nothing within the work.
> * -e switch isn't recommended due to invalid file names
> * For unzipping, read [3 and 4](https://github.com/Jeffchen54/KMP-Kemono-Downloader/wiki/Getting-Started#3-7-zip)

## UTILITIES - Things that can be done besides downloading

        --UPDATE : Update all tracked artist works

> * --UPDATE is an Experimental feature, needs more testing

## TROUBLESHOOTING - Solutions to possible issues

        -z --httpcode "500, 502,..." : HTTP codes to retry downloads on, default is 429 and 403
        
        -r --maxretries <#> : Maximum number of HTTP code retries, default is infinite
        
        -h --help : Help
        
        --EXPERIMENTAL : Enable experimental mode
        
        --BENCHMARK : Benchmark experiemental mode's scraping speed, does not download anything

>* --httpcode is very helpful as Kemono uses a variety of http codes to rate limit its users. View KMPDownlaoder's logs when files failed to download to check if a http code is being used to rate limit.
>* --maxretries is the number of retries used to retry downloads for http codes described by --httpcode, if a code is caught which isn't registered, the download will automatically be registered as a failure and written to log.
>* --EXPERIMENTAL mode downloads by fetching all urls first then downloading while the default downloading mode processes artist works one by one. Experimental mode is recommended for smaller download sizes as it has a helpful progress bar as opposed to the default mode. However, default mode may be faster (and more unstable) as there are up to 2x active number of threads at once compared to experimental mode.

# Bulk File Download
An example bulk file ("examples.txt") has been included.

A bulk file is a text file where each line is either a url in one of the supported url formats or a new line. The contents of the example file is included below:
>
> https://kemono.party/patreon/user/572297/post/64470250
>
> https://kemono.party/patreon/user/572297?o=50
>

# Supported URL formats:

Downloads all artist works:
>https://kemono.party/service/user/xxxxxx


Downloads all artist works on that specific page:
>https://kemono.party/service/user/xxxxxx?o=25


Downloads specific artist work
>https://kemono.party/service/user/xxxxxx/post/xxx

# Important Discord Information
There are some discord posts which contain millions of posts, downloading Discord servers will take several days as well as needing a significant amount of memory.

# Logging
<TODO>

# Example Usage
## Minimum switches:
`python KMPDownloader.py -d "."`

Downloads to the current directory. User is told to input a valid Kemono.party url.

## Highly Customized Run:
`python KMPDownloader.py --threadct 3 --track --unzip --unpacked --EXPERIMENTAL -z "429, 403, 502" -d "E:\User Files\gallery"`

Use 3 threads, add downloaded archives to updater database, unzip files automatically, download files in unpacked file structure, download using fetch-all then download approach, retry on http codes 429, 403, 502, download to "E:\User Files\gallery".

## Bulk download
`python KMPDownloader.py –d "." –f "./example.txt"`

Bulk download url from example.txt to current directory