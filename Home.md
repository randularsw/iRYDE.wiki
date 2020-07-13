# AccessCurrent User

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

## Use in html:
`{context.state}`
