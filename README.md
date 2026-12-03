# BBB SmartStaff Documentation

Documentation for the prototype data-driven staffing system for Berlin
swimming pools. It covers visitor forecasting, calendar and weather data,
staffing requirements, shift scheduling, and operational simulations.

The documentation is published with GitHub Pages:
<https://olebo.github.io/bbb_smartstaff_site/>.

## Build locally

Install [Zensical](https://zensical.org/) and build the site:

```sh
python -m pip install zensical
zensical build
```

The generated site is written to `site/`. To preview it locally:

```sh
zensical serve
```

## Deployment

Pushing to `main` or `master` runs the workflow in
`.github/workflows/docs.yml`, builds the documentation, and deploys it to
GitHub Pages. The repository's Pages build and deployment source should be
set to **GitHub Actions**.

## Usage

The source code and documentation are protected by copyright. No reuse license
is granted by publishing this repository. See [docs/COPYRIGHT.md](docs/COPYRIGHT.md)
for details.
