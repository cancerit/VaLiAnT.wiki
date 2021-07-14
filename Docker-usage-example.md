Pull the Docker image from [Quay.io](https://quay.io):

```sh
VERSION=2.0.0
VALIANT_DOCKER_IMAGE="quay.io/wtsicgp/valiant:${VERSION}"

docker pull ${VALIANT_DOCKER_IMAGE}
```

Run the [cDNA example](https://github.com/cancerit/VaLiAnT/tree/main/examples/cdna) with the Docker image (from `examples/cdna`):

```sh
# Set absolute paths to local directories
HOST_INPUT="${PWD}/input"
HOST_OUTPUT="${PWD}/output"

# Set mount points
INPUT=/input
OUTPUT=/output

# Set input paths (relative to the mount point)
TARGETONS="${INPUT}/cdna_targeton.tsv"
FASTA="${INPUT}/BRCA1_NP_009225_1_pCW57_1.fa"
ANNOT="${INPUT}/cdna_annot.tsv"

# Set parameters
SPECIES=human
ASSEMBLY=pCW57.1

# Create output directory
mkdir -p "${HOST_OUTPUT}"

# 1. Mount the input directory as a read-only volume
# 2. Mount the output directory as a writable volume
# 3. Run the `valiant cdna` command
docker run \
    -v "${HOST_INPUT}":"${INPUT}":ro \
    -v "${HOST_OUTPUT}":"${OUTPUT}" \
    ${VALIANT_DOCKER_IMAGE} \
        valiant cdna \
            "${TARGETONS}" \
            "${FASTA}" \
            "${OUTPUT}" \
            "${SPECIES}" \
            "${ASSEMBLY}" \
            --annot "${ANNOT}" \
            --adaptor-5 'AATGATACGGCGACCACCGA' \
            --adaptor-3 'TCGTATGCCGTCTTCTGCTTG'
```

It should be noted that the input and output directories passed as arguments to the `valiant` command should correspond to the paths of their mount points (in this example, stored in the `INPUT` and `OUTPUT` environment variables). For more information on Docker volumes, see the [official documentation](https://docs.docker.com/storage/volumes/).

Please remember to double quote environment variables that contain spaces when passing them as arguments or options to the `valiant` command.