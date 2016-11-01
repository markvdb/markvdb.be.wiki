* Delete all objects of one type:
<pre>ModelName.objects.all().delete()</pre>
* Create two ForeignKey related objects with one form:
<pre>
def author_and_book(request):
    if request.method == 'POST':
        author_form = AuthorForm(data=request.POST, prefix='author')
        book_form = BookForm(data=request.POST, prefix='book')
        if author_form.is_valid() and book_form.is_valid():
            author = author_form.save()
            book = book_form.save(commit=False)
            book.author = author
            book.save()
            return redirect(author)
    else:
        author_form = AuthorForm()
        book_form = BookForm()

    context = {
        'author_form': author_form,
        'book_form': book_form,
    }
    return render(request, 'app/author_create.html', context)
</pre>