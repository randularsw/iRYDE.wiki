# In Class components
static contextType = UserContext;

## Access user when page load:
***
### async componentDidMount() {
###     const userData = await this.context.currentUser();
###     this.setState(userData);
###     console.log("userData", userData);
### }
***

## Use in html:
`{this.context.state}`


# In Fuctional components
const context = useContext(UserContext);

## Use in html:
`{context.state}`
