create.md
from bookshelf.models import Book

book = Book.objects.create(title="1984", author="George Orwell", publication_year=1949)
book

output
<Book: 1984 by George Orwell (1949)>



retrieve.md
book = Book.objects.get(id=1)
book.title, book.author, book.publication_year

output
('1984', 'George Orwell', 1949)


update.md
book = Book.objects.get(id=1)
book.title = "Nineteen Eighty-Four"
book.save()
book.title

output
'Nineteen Eighty-Four'



delete.md
book = Book.objects.get(id=1)
book.delete()

Book.objects.all()

output
<QuerySet []>


