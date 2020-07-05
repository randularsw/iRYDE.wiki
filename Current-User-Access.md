# Access in Class components (In the beginning of the class)
`static contextType = UserContext;`

## Get user when page load (in ComponentDidMount method)
***
### async componentDidMount() {
###     const userData = await this.context.currentUser();
###     this.setState(userData);
### }
***

## Use in html:
`{this.context.state}`

# Access in Functional components
`const context = useContext(UserContext);`

## Get user when page load (In the beginning of the function)
`const userData = await this.context.currentUser();`

## Use in html:
`{context.state}`
