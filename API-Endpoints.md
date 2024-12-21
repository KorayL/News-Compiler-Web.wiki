### GET `/api/articles/recent`
- <u>Description</u>: Gets articles fetched within the past 24-hours sorted by the date published. Articles are not required to have a date of publishing, as such, these will be at the end of the returned list.

```
[
    {
        "id": 0,
        "title": "Test Article Title",
        "body": "test body",
        "timePublished": "2024-12-20T09:50:46",
        "timeFetched": "2024-12-20T10:50:43",
        "source": "US_NEWS",
        "articleUrl": "example.com",
        "imageUrl": "exmaple.com/image.png",
        "category": "BUSINESS"
    },
    {
        "id": 1,
        "title": "This is another unique article title!",
        "body": "This is another body.",
        "timePublished": "2024-12-21T11:49:23",
        "timeFetched": "2024-12-21T12:43:22",
        "source": "REUTERS",
        "articleUrl": "example.com",
        "imageUrl": "exmaple.com/image.png",
        "category": "US_POLITICS"
    }
]
```

---