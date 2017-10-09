**Pagination is a mechanism to break a large data set into smaller chunks.**

The approach used here only needs to get the page and the number of result per page for a query. 

    public Page<DbAnswer> getFeeds(int pageNo) {
		PageRequest request = new PageRequest(pageNo, SIZE, Sort.Direction.DESC, "date");
		return ansRepo.findAll(request);
    }

SIZE is the number of answers needed and pageNo starts from 1 till the end. Sort.Direction.DESC is used to access the data in descending order(date).

Once the answers are requested for the given SIZE, the result is stored as a pagealbe object and in the next request the pageNo is incremented by 1. In the next request the starting index of answers is previous value of SIZE+1 and the ending index is the current value of SIZE added to the previous value. 

This pageable object is then converted into Answer object.