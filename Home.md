# Hello World
` public async Task<IActionResult> Edit(int? id)
        {
            if (id == null || _context.Posts == null)
            {
                return NotFound();
            }

            var post = await _context.Posts.FindAsync(id);
            if (post == null)
            {
                return NotFound();
            }
            ViewData["AuthorId"] = new SelectList(_context.Authors, "Id", "CreatedBy", post.AuthorId);
            ViewData["CategoryId"] = new SelectList(_context.Categories, "Id", "CreatedBy", post.CategoryId);
            return View(post);
        }`