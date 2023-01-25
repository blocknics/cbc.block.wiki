# Migrate to github
Because github is more familiar to developers, easier to get people to contribute

### Organization name (on github)
The old name "fenics-app" was meant to attract and collect other projects under the same umbrella. This never happened. Still, it's nice to have an official org (team) name rather than being under a personal account.
- Could use the https://github.com/simula/
- Otherwise, what should we be called? blockwise? fenics-block? block-something? Hopefully, something that can be used for other related packages as well. For example
  - the upcoming cbc.blockx,
  - possibly existing packages like fenics_ii (if desired)
  - papers, data, ...

# Improve test coverage
- automated tests and deployment (CI/CD)
- write tests, most importantly for new code

# Clean up old baggage
- remove dead (unused) code
- decide
  - python support (suggest: 3.8+)
  - mpi support (yes/no, if yes: mark unsupported parts)
  - native trilinos support (yes/no)

# Development process
- PR reviews
- doc strings

# Coming up
- fenicsx/dolfinx
- 