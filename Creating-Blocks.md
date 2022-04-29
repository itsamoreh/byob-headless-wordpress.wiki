![BYOB](https://user-images.githubusercontent.com/12365909/166057263-83eb6871-2f56-4be5-a08a-497aad1d0826.png)

There are 5 steps to creating a block with the BYOB starter. Steps 1-3 are for the `backend`. Steps 4 and 5 are for the `frontend`.

1. Create an ACF block
   * Register the block inside a `site-acf` plugin

2. Create fields for the block
   * Copy field php to the `site-acf` plugin if you don't want to depend on database exports

3. Add the block to the allowlist
   * Allowlist is located in `byob.php`

4. Create block component
   * Add a new react component in `frontend/src/components/blocks`

5. Display the block
   * Add GraphQL query in `blocks.js` partial
   * Add case statement in `display-block.js`


